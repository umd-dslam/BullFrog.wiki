We experimentally evaluate the lazy migration algorithms of bullfrog and compare their performance under various configurations against two baselines. 

- In eager migration, the system immediately physically moves all data stored under the old schema into tables in the new schema prior to becoming available to client requests over the new schema.

- In multi-step migration, a schema change is registered with the system ahead of time, and the system copies data into the new schema in a background process. Reads are served from the old schema, while writes go to both schemas.