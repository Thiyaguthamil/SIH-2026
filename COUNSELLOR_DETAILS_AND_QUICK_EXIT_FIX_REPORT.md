# AURA — Fix Counsellor Details + Restrict Quick Exit: Implementation Report

**Date:** 2026-09-15  
**Status:** COMPLETE & VERIFIED  
**Servers Running:** http://127.0.0.1:8501 (frontend) + http://127.0.0.1:5000 (backend)

---

## 1. Root Cause of Counsellor Information Loading Problem

The counsellor card in the Victim interface had **three compounding bugs**:

### Bug 1: Field Name Mismatch (CRITICAL)

The frontend accessed `contact.name`, `contact.phone`, `contact.email`, `contact.district_officer` but the `contacts` table returns `contact_name`, `contact_phone`, `contact_email`, `district_officer_contact`. Every field was `undefined` → fell back to "Awaiting Assignment" / "--".

### Bug 2: Wrong Data Source (ARCHITECTURAL)

The counsellor card read from the `contacts` table (emergency contacts), NOT from the `assignments` table. When a State Officer assigned a counsellor via `/api/state_officer/assign`, only the `assignments` table was updated. The `contacts` table was never touched. The two systems were completely disconnected.

### Bug 3: No API for Assigned Counsellor

There was no endpoint to retrieve the assigned counsellor's details for a specific victim. The victim had no programmatic way to discover who their counsellor was.

### Data Flow — Before vs. After

**Before (broken):**
```
contacts table → get_contact(victim_id) → {contact_name, contact_phone, ...}
→ frontend accesses contact.name (UNDEFINED) → fallback values
```

**After (fixed):**
```
assignments table → get_assigned_counsellor_for_victim(victim_id)
→ JOIN users table → {name, phone, email, ...}
→ new API endpoint → frontend uses correct fields → real counsellor data
```

---

## 2. Files Changed

| File | Changes |
|------|---------|
| `database.py` | +1 new function: `get_assigned_counsellor_for_victim()` |
| `server.py` | +1 new endpoint: `GET /api/my_counsellor/<victim_id>`, updated imports |
| `templates/index.html` | Updated `loadMyCase()` to fetch from new API, wrapped Quick Exit in `victim-only` |

---

## 3. API/Backend Changes

### New Endpoint

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/my_counsellor/<victim_id>` | GET | Returns the active assigned counsellor's details for a victim |

**Response when assigned:**
```json
{
  "user_id": "counsellor_01",
  "name": "Dr. Ananya Sharma",
  "phone": "+91 9829988776",
  "email": "dr.ananya@statehospital.gov.in",
  "qualification": null,
  "specialization": null,
  "experience": null,
  "district": "Jaipur",
  "state": "Rajasthan",
  "assigned_date": "2026-09-15 10:42:21",
  "assignment_status": "ACTIVE"
}
```

**Response when unassigned:** `null`

---

## 4. Database Queries/Data Fields Used

### New Function: `get_assigned_counsellor_for_victim(victim_id)`

```sql
SELECT c.user_id, c.name, c.phone, c.email, c.qualification,
       c.specialization, c.experience, c.district, c.state,
       a.assigned_date, a.status as assignment_status
FROM assignments a
JOIN users c ON a.counsellor_id = c.user_id
WHERE a.victim_id = ? AND a.status = 'ACTIVE'
ORDER BY a.assigned_date DESC
LIMIT 1
```

This queries the `assignments` table for the ACTIVE assignment, JOINs with the `users` table to get the counsellor's full details, and returns a single row.

---

## 5. Frontend Changes

### `loadMyCase()` Function

**Before:** Single API call to `/get_user_analytics/<user_id>`, used `contact.name`, `contact.phone`, `contact.email`, `contact.district_officer` (all undefined due to field mismatch).

**After:** Parallel API calls to both `/get_user_analytics/<user_id>` AND `/api/my_counsellor/<user_id>`. Uses counsellor data from the new endpoint. Falls back to contacts table if no assignment exists.

```javascript
const [analyticsRes, counsellorRes] = await Promise.all([
    fetch(`${BACKEND_URL}/get_user_analytics/${currentUser.user_id}`),
    fetch(`${BACKEND_URL}/api/my_counsellor/${currentUser.user_id}`)
]);
```

### Counsellor Card Rendering

```javascript
if (counsellor && counsellor.name) {
    // Use assignment data
    counsellorName = counsellor.name;
    counsellorPhone = counsellor.phone || '--';
    counsellorEmail = counsellor.email || '--';
    counsellorEmergency = contact.district_officer_contact || '--';
} else if (contact.contact_name) {
    // Fallback to contacts table
    counsellorName = contact.contact_name;
    ...
}
```

---

## 6. How Active Assignment Determines Displayed Counsellor

1. `loadMyCase()` calls `GET /api/my_counsellor/<victim_id>`
2. Backend queries `assignments` table for `WHERE victim_id = ? AND status = 'ACTIVE'`
3. If found, JOINs with `users` table to get counsellor details
4. Returns counsellor name, phone, email, etc.
5. Frontend displays the counsellor info in the card

**If victim is reassigned:**
- Old assignment status changes to `REASSIGNED`
- New assignment has status `ACTIVE`
- Query finds the `ACTIVE` one → displays new counsellor

**If victim becomes unassigned:**
- No ACTIVE assignment exists
- API returns `null`
- Frontend shows "Awaiting Assignment" / "--"

---

## 7. Quick Exit Role Restriction

### Problem
The Quick Exit button (line 451) had no role-based visibility. It was always visible to all roles.

### Solution
Wrapped the button in a `<div class="victim-only">` container. The existing `applyUserRoleUI()` function already handles `.victim-only` elements:
- Line 1820: Hides all `.victim-only` elements by default
- Line 1828: Shows them only when `currentUser.role === 'victim'`

### Result
| Role | Quick Exit Visible? |
|------|-------------------|
| victim | YES |
| counsellor | NO |
| state_officer | NO |

---

## 8. Testing Performed

### Victim (victim_01 / pass123)
| Test | Result |
|------|--------|
| Login | ✓ Success |
| Quick Exit visible | ✓ Yes (wrapped in victim-only) |
| Assigned counsellor loads | ✓ Dr. Ananya Sharma, +91 9829988776 |
| Unassigned victim shows fallback | ✓ victim_04 returns null → "Awaiting Assignment" |

### Counsellor (counsellor_01 / counsel123)
| Test | Result |
|------|--------|
| Login | ✓ Success |
| Quick Exit hidden | ✓ Yes (victim-only class hides it) |
| Dashboard works | ✓ Unchanged |

### State Officer (state_officer_01 / state123)
| Test | Result |
|------|--------|
| Login | ✓ Success |
| Quick Exit hidden | ✓ Yes (victim-only class hides it) |
| Dashboard works | ✓ Unchanged |
| Assignment management works | ✓ Unchanged |

### API Tests
| Endpoint | Result |
|----------|--------|
| `GET /api/my_counsellor/victim_01` | ✓ Returns counsellor details |
| `GET /api/my_counsellor/victim_04` | ✓ Returns null (unassigned) |
| `POST /api/login` (all roles) | ✓ All work |
| `GET /` (frontend) | ✓ Loads (175,596 bytes) |

---

## 9. Remaining Limitations

1. **Email/qualification/specialization/experience fields are null** for existing counsellors because they were created before these fields were added to the schema. New counsellors created via the State Officer's "Add Counsellor" form will have these fields populated.

2. **Emergency contact** falls back to the `contacts` table's `district_officer_contact` field, which is only seeded for 3 victims. Other victims will see "--" for emergency even if they have an assigned counsellor.

3. **No real-time updates** — if a counsellor is reassigned while the victim is viewing their case, they need to refresh/reopen the tab to see the change.

---

*Report generated: 2026-09-15*
