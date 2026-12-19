# Offline Sync Specification 

## Local Queue
- Store pending mutations in local SQLite with a UUID and UTC timestamp.
- Retain queued entries across app restarts until acknowledged by the API

## Sync & Retry Rules 
- Flush queue automatically when network connectivity returns.
- Use exponential backoff (5s, 15s, 45) on 5xx responses; surface 4xx errors to the user.
