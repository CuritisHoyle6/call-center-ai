# Database Migration Task

**Branch**: `feat/migrate-db-mongodb`
**Goal**: Migrate from Azure Cosmos DB to MongoDB.

## Tasks

1. Create `app/persistence/mongodb.py` implementing `IStore` with `pymongo`.
2. Replace `CosmosDbStore` with `MongoDbStore` in dependency injection.
3. Update configuration to support MongoDB connection string.
4. Verify CRUD operations and data persistence.
