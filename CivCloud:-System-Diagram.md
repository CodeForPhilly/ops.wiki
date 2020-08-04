This is a bad ASCII illustration to serve as a placeholder for a real diagram yet to be created. For more detailed references on system design, check out the [Entities](CivCloud%3A-Entities) and [Subsystems](CivCloud%3A-Subsystems) pages.

```
|----------|                 |-------------|
|  admins  |---- ingest ---> | cloud sites |-------------|
|----------|                 |-------------|             |                   |------------------------|
                                                         |--- deployment --> | infrastructure backend |
|----------|                 |-------------------|       |                   |------------------------|
|  users   |---- ingest ---> | project resources |-------|
|----------|                 |-------------------|

```