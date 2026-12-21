# Phase 7 — Security Audit Logging

**Objective:** Verify security-relevant operations are recorded and traceable to the responsible admin — checked in the UI and independently in the database.

**Status:** Not started
**Prerequisites:** Phases 3–4 produce the events to look for. `LOG_AUDIT_TO_DB: true` is set.

**Tests:** AUD-001 – AUD-009

---

## Where to look

- **UI:** Supervision Functions → Audit Log (filter by event type, admin, target).
- **Database:** audit records are stored in MariaDB (table typically `AuditRecordData`; confirm with `SHOW TABLES`).

```bat
kubectl exec -it mariadb-0 -- mariadb -u root -p ejbca
```

```sql
SHOW TABLES LIKE '%Audit%';
DESCRIBE AuditRecordData;
SELECT timeStamp, eventType, eventStatus, authToken, searchDetail1, searchDetail2
FROM AuditRecordData
ORDER BY timeStamp DESC
LIMIT 20;
```

Column names may differ in 9.9.0 — adjust after `DESCRIBE`. `timeStamp` is usually epoch milliseconds: `FROM_UNIXTIME(timeStamp/1000)`.

Read-only queries only. Never modify audit rows (audit records may be integrity-protected; editing them would also invalidate your evidence).

---

## Evidence per event

| Field | Value |
|---|---|
| Event type | |
| Timestamp | |
| Actor (admin cert DN) | |
| Target (end entity / serial / profile) | |
| Result (success/failure) | |
| Sequence / correlation ID | |

---

## Notes

- **AUD-008:** pick three events; confirm UI and DB agree on type, time, actor, and target.
- **AUD-009:** don't assume denied requests are logged. Run AUTH-006 and record what appears, at which layer. A request rejected by nginx never reaches EJBCA, so it won't be in the EJBCA audit log at all — a useful observation in itself.

---

## Exit criteria

- Expected events identified and located in both UI and DB.
- Access to audit information tested (AUD-004, AUD-005).
- At least AUD-001 automated (e.g., REST/DB query after an API enrollment).

## Results log

| Date | ID | Result | Evidence | Notes |
|---|---|---|---|---|
| | | | | |
