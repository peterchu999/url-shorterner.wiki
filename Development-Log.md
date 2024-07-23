# Welcome to the url-shorterner Development Log!

This page would document the development system design, and learning per version

## Version 2.0

### [Feature] Custom Url

Implements a new feature based on this(idea log#1)(https://github.com/peterchu999/url-shorterner/wiki/Idea#functionality-idea)

The `custom url` feature follow `generate url` flow with just a different database so both won't get conflicted by each other.
here is the flow for creating `custom-url`

```mermaid
    sequenceDiagram
        participant Client
        participant GoServer as Server
        participant MongoDB as Database

        Client->>GoServer: Send `long-url` & `short-url`
        GoServer->>MongoDB: Check the `custom-url` document whether `short-url` exists
        MongoDB-->>GoServer: Return result
        alt `short-url` exists
           GoServer->>Client: return 400, short-url already taken
        else
           GoServer->>MongoDB: Store `short-url` and `long-url` in `custom-url` document
           GoServer-->>Client: Return `short-url`
        end

```

#### Reasoning
I decided to seperate `custom-url` and `url` document because the optimization option when combining them took tremendous resources and very hard to manage, therefore separating the document would make the conflict go away. the ux when user use the short url were not really different, it just took different path `/t/{short-url}` vs `/c/{custom-short-url}`.

### [Optimization] Cache Redirect Path

Optimization were based on this (idea log#1)[https://github.com/peterchu999/url-shorterner/wiki/Idea#optimization-idea]

The flow changes from the previous one [redirect flow](https://github.com/peterchu999/url-shorterner/wiki/Development-Log#apps-flow)
to this
```mermaid

    sequenceDiagram
        participant Client
        participant GoServer as Server
        participant Redis as Redis
        participant MongoDB as Database

        Client->>GoServer: Send request with `short-url` as path
        
        GoServer->>Redis: Check `shortUrl` key for `long-url`
        alt Long URL found in redis
            Redis-->>GoServer: Return long-url
            GoServer-->>Client: Redirect to long-url
        else Long URL not found in cache
            GoServer->>MongoDB: Check url document for long-url
            MongoDB-->>GoServer: Return long-url
            GoServer->>Redis: Store long-url in cache
            GoServer-->>Client: Redirect to long-url
        end
```

Implementation could be check on this [Redis Implementation PR](https://github.com/peterchu999/url-shorterner/pull/4)

#### Issue Found
- After several test, the redis cache were having slower response time and fewer throughput (need to check on the implementation)

### [DX] Dockerize App & Setup Hot / Live Reload

#### Why ?
- Hot / Live reload were improving developer experience by far as we don't need to stop and restart server every time there is a changes
- Dockerize Apps help me on running my apps on other device, it help me on managing dependencies (database, cache server, message queue, etc). Moreover, it help me on testing several cases on system design (limiting cpu / storage usage).
- Dockerize Apps would also later on when the system scale and there is a need to spawn several instances.

#### Learning / Implementation
changes could be seen in this 2 PR:
- [Dockerize App](https://github.com/peterchu999/url-shorterner/pull/3/)
- [Hot / Live Reload](https://github.com/peterchu999/url-shorterner/pull/1)

New Fact Learned
- To implement hot / live reload, i'm using [gin](https://github.com/codegangsta/gin) cli tools that help us to restart server when code change.
- To Dockerize Apps it's pretty straightforward, we just need `Dockefile` containing set of instruction the `instace` machine should perform. with `Dockerfile` we could build our apps image / snapshot that could be used to run as an instance in a container.
- To have multiple dependencies (database, cache, other service) image, we could use `docker compose` and `docker-compose.yml` to list out our system requirement.


#### Issue with current improvement:
- Hot / Live reload only recompile code after first http request, which make testing the very first request result in failed
- After several optimization on `Dockerfile` and `docker-compose.yml`, we could perform hot reload from docker but the build phase took quite long. for some reason mongoDB took liek 1 - 2 minutes to connect.

### [Issue] Handling url_indexes empty document

Flow improvement based on [idea#issue#3](https://github.com/peterchu999/url-shorterner/wiki/Idea#issue).

the solution were pretty straightforward as we just need change 2 flow:
- when document *url_indexes* were empty, put a default value of 0 in the code level
- perform `upsert` operation instead of `update` on url generation and *url_indexes* update.

Implementation of the changes could be seen on [PR link](https://github.com/peterchu999/url-shorterner/pull/3/commits/45e0b5bda1749aabcc15a040d0e43dfb8d165305)

###[Issue] Handling Race Condition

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