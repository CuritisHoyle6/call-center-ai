# Storage Migration Task

**Branch**: `feat/migrate-storage-oss`
**Goal**: Migrate from Azure Blob Storage to Aliyun OSS.

## Tasks

1. Create `app/persistence/oss.py`.
2. Replace `azure_blob_storage` usage with OSS adapter.
3. Verify file upload/download functionality.
