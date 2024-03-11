
## Media item sync
*This step ensures that certain meta-data of any photos or videos in Google Photos store has been downloaded into LifeTimeLines storage*

A. Identify set of time ranges that have NOT been synchronized
- this step with return a result as a list of objects with start & end time ranges
- each range represents a range of time that has still nto be synchronized

B. For each time range: synchronize media-items in that range
- this will be a step that iterates over each of the time ranges returned in step A, and for each will synchronize that time range
- By synchronize, this means that the meta-data of all photos media items stored at google photos that were created within that time range will be downloaded and stored in the MediaItemsTable
- at the end of the process, there will be a record captured in the LatestItemUpdatedTimeTracker table that holds the timestamp of when the last record was stored in the MediaItemsTable

## Album item sync
*This step ensures that for any album defined in Google Photos that has been identified as an "entity album" that the media items contained in those albums is downloaded into LifeTimeLines storage*

C. Retrieve the set of entity media-item albums
- this will connect to google photos and will retrieve the list of albums, and then will intersect that list with the entities stored in the Peron entity tables.  This is done to identify media-item albums that are linked to person entities
- the end result of this step is a list of albums to be synchronized

D. For each entity album retrieved in the last step, task is to synchronize that album
- for each of the entity albums retrieved in step C, this step will incrementally synchonize the media items contained within that album
- here what we mean synchronized is that a record of the media item contained in the album will be stored in the AlbumItemsTable, for all media items contained in that album.
- at the end of this entire process, there will be a record captured in the LatestItemUpdatedTimeTracker table that holds the timestamp of when the last record was stored in the AlbumItemsTable

## Curate media item days
*A media item day is the collection of all of the media items (photos & vidoes) that were created on a given day.  It is useful for requests that ask for media items created on a given day*

E. Identify date ranges that have NOT been curated into media-item days
- there will be a process named MID that consumes items from the MediaItemsTable and from it will create media item day artifacts.  

- there will be a record maintained in the ConsumedItemsTimeTracker table which holds the timestamp of the record that was last processed by the specific conssuming process MID.  At the start, there will be no record for the consumer MID and the MediaItemsTable.  therefore the MID process will start at the beginning and process all the records in the MediaItems table.
- after the MID process finishes processing records in MediaItems table, it will upsert a record in the ConsumedItemsTimeTracker table to record the timestamp of the last record of the MediaItems table that was consumed by the MID process.
- the next time, after more media items have been retrieved, this process will know where it left off in that table, as well as when it ends
- the MID process will incrementally process unprocessed media items, consuming N items from the MediaItems table.  After processing those, it resets the timestamp in the ConsumedItemsTimeTracker table, and the it repeats on a subsequent call, until the timestamp of the last item processed reaches the timestamp of the last items updated.

F. For each step in the incremental processed described in step E, MID will curate a media-item day for the items in a date
- the result will be stored in a MediaItemsDay table, which is keyed by date and which holds all media items for that date.
- storing this record in the mediaItemsDay table will also upset a record in the LatestItemUpdatedTimeTracker table which will holds the timestamp of when the last record was stored in the MediaItemsDay table

## Curate Media Item Entity entries in the media-item-to-entities table
*MediaItem Entity Artifacts are json documents, one per media-item, that have attributes for the actor-entities that are present in the media-item.  These documents are placed into a folder from where they can be loaded into SOLR.*

G. First step is to update or create entries in media-item-to-entities table in LTL storate
- The key point to note here is that each album is associated with a distinct LTL entity, and the fact that a media item is contained within a specific album indicates that that media item has that entity as one of media item's subjects.
 - The media-item-to-entities table in LTL storate is used to hold the set of entities represented in any given media item
- to do this, we consume all new media items in the AlbumItems table, and for each item found, we identify the entity of the album that the item is contained in, and we add that entity to the media item in the media-item-to-entities table in LTL storate.
- we use the ConsumedItemsTimeTracker table to identify which items in the AlbumItems table are in fact the new items to be processed

## Create Media Item Entity Artifacts to be indexed

H. The next step will consume new or updated items in the media-item-to-entities table, and for each it will create artifacts that can be loaded into the SOLR indexing engine

I. Load media-item-entity artifacts into the SOLR indexing engine

## Flow Dependencies

```mermaid

graph TD
    A[A. retrieve time 
    ranges NOT synchronized] --> B[B. synchronize media-items 
    in each range] --> G
    B --> E
    C[C. Retrieve set of 
    entity-albums] --> D[D. synchronize media-items 
    in each entity-album] --> G
    E[E. Identify ranges 
    that have NOT been curated into 
    media-item days] --> F[F. Curate media-item days 
    for each range identified]
    G[G. upsert entries into the 
    media-item-to-entities table] --> H[H. Create Media Item 
    Entity Artifact files] --> I[I. Load media-item-entity 
    artifacts into the 
    SOLR indexing engine]
    subgraph "Media item sync"
    A
    B
    end
    subgraph "Album item sync"
    C
    D
    end
    subgraph "Curate Media-item Days"
    E
    F
    end
    subgraph "Curate & Index Media-item Entities"
    G
    H
    I
    end
    
```

