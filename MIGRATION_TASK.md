# Communication Service Migration Task

**Branch**: `feat/migrate-comm-ccc`
**Goal**: Migrate from Azure Communication Services (ACS) to Aliyun CCC (Cloud Call Center).

## Tasks

1. Rewrite `app/main.py` to handle Aliyun CCC WebSocket protocol.
2. Implement `app/persistence/aliyun_ccc.py` (if needed for state).
3. Update call control logic (answer, hangup, transfer).
4. Verify audio streaming and call lifecycle.
