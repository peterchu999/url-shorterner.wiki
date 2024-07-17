# Welcome to the url-shorterner Development Log!

This page would document the development system design, and learning per version

## Version 2.0

### Handling url_indexes empty document

Flow improvement based on [idea#issue#3](https://github.com/peterchu999/url-shorterner/wiki/Idea#issue).

the solution were pretty straightforward as we just need change 2 flow:
- when document *url_indexes* were empty, put a default value of 0 in the code level
- perform `upsert` operation instead of `update` on url generation and *url_indexes* update.

Implementation of the changes could be seen on [PR link](https://github.com/peterchu999/url-shorterner/pull/3/commits/45e0b5bda1749aabcc15a040d0e43dfb8d165305)

### Handling Race Condition

system improvement based on [idea#issue#1](https://github.com/peterchu999/url-shorterner/wiki/Idea#issue).

**Facts Learn**
the race condition happen because each http request were treated as individual goroutine, means that if there is more core and the machine, parallel computation on each http goroutine could happen.

**Issue Resolution**
on this [PR](https://github.com/peterchu999/url-shorterner/pull/2), I handle the concurrent request issue to perform url generation, by binding the `service` level code into a struct and mutex. When bind with mutex, the service function that perform short url generation could be lock so the race condition won't happen across goroutine, as it need to wait the resource to be unlocked / release.

## Version 1.0

### System Design

- ### Architechture

  ```mermaid
  graph TD
      A[Client] -->|HTTP Requests| B["Go Server (Gin)"]
      B -->|CRUD Operations| C[MongoDB]

      subgraph Backend
          B
          C
      end
  ```

  **Reasoning:**

  - **Database :**
    I choose mongoDB(NoSql) database to be the database because of:

    - **Performance:**
      mongoDB have a high read performance compared to sql based database. it could be optimize even more with proper indexing. read performance were more important on url shorterner apps as user would use the sort url redirection feature more often which require mechanism to check the map on database than create a new short url.
    - **Data Structure:**
      our current apps were simply store map of short and long url on database and have no short of heavy relationship across table capabilities.
    - **BASE:**
      As our url shorterner apps main feature is redirecting shortUrl to longurl, the availibility would be more needed. Soft state are prefered as our data doesn't need to be perfectly consistent accross database.


- ## Apps Flow

  Current version of project just have 2 flow (creating short url & redirect at short url)

  - creating short url:

    ```mermaid
    sequenceDiagram
        participant Client
        participant GoServer as Server
        participant MongoDB as Database

        Client->>GoServer: Send `long-url`
        GoServer->>MongoDB: Check `url_indexes` for current `count`
        MongoDB-->>GoServer: Return current `count`
        GoServer->>GoServer: Generate `short-url` based on `count`
        GoServer->>MongoDB: Store `short-url` and `long-url` in `url` document
        GoServer->>MongoDB: Increment `count` in `url_indexes`
        GoServer-->>Client: Return `short-url`

    ```

    **Reasoning:**

    - i create the `url_indexes` document to keep track the number of `url` map i have in my `url` document. it's much faster than to doing `count()` operation on `url` document each time a new `url` are being generated.

  - redirecting short url:

    ```mermaid

    sequenceDiagram
        participant Client
        participant GoServer as Server
        participant MongoDB as Database

        Client->>GoServer: Send request with `short-url` as path
        GoServer->>MongoDB: Check `url` document for `long-url`
        MongoDB-->>GoServer: Return `long-url`
        GoServer-->>Client: Redirect to `long-url`

    ```

    **Reasoning**

    - long url should be fetch from the database in this version to keep the simplicity and pursue the functionality. optimization would be done on this part on later version