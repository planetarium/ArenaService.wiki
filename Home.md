# How ArenaService Works

The **ArenaService** is responsible for managing Arena-related logic outside the Nine Chronicles blockchain. It is built on the core battle logic defined in [Battle.cs](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Arena/Battle.cs) and handles everything from matchmaking and ticket management to ranking updates and participant tracking.

---

# PostgreSQL and Redis

The database models are defined in the [ArenaService.Shared/Models](https://github.com/planetarium/ArenaService/tree/main/ArenaService.Shared/Models) directory.  
ArenaService uses **PostgreSQL** as its primary data store.  
Below is the current schema diagram:

![diagram](https://github.com/user-attachments/assets/c1acc461-b023-430f-a3f7-b4dc6b5ae350)

**Redis** is used to cache frequently accessed data, such as:

- The current block index from the Nine Chronicles chain  
- Ranking boards (for both current and next rounds)  
- Additional Arena metadata

---

## Season and Round Management

ArenaService organizes gameplay into **Seasons** and **Rounds**, defined in corresponding database tables.

Each **Season** covers a specific block range.  
Within each season, **Rounds** are defined with a fixed block interval. Each round resets tickets and determines matchmaking periods.

<img width="659" alt="image" src="https://github.com/user-attachments/assets/f721b842-1092-4e93-89d7-1722723872d2" />
<img width="267" alt="image" src="https://github.com/user-attachments/assets/9e24d23b-b668-4a1b-a875-feec2be2d205" />

The [CacheBlockTipWorker](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Worker/CacheBlockTipWorker.cs) periodically checks the Nine Chronicles chain to determine the current block height and stores it in Redis. It also tracks the active season and round and updates them in cache accordingly.

<img width="1152" alt="image" src="https://github.com/user-attachments/assets/aefea6d3-0ecf-4f98-875d-6ce89eac9bc6" />

Whenever a new round is detected, **tickets are reset** and the **active ranking board** switches to match the new round.

<img width="955" alt="image" src="https://github.com/user-attachments/assets/b96e1560-ccac-495e-b49e-b3ba142098cd" />

---

## User Registration and Participation

To participate in Arena battles, users must authenticate with a **JWT signed using their Nine Chronicles private key**. This token is verified by the [ES256KAuthenticationHandler](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Auth/ES256KAuthenticationHandler.cs) and includes the following claims:

- Avatar address  
- Nine Chronicles address  
- Expiration time  
- Other metadata

(See [this discussion](https://github.com/planetarium/ArenaService/discussions/33) for more details.)

The client generates the JWT and registers the user via the [UserController](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService/Controllers/UserController.cs#L50) endpoint.  
This registration is performed every time the official client is launched to ensure up-to-date user records.

<img width="914" alt="image" src="https://github.com/user-attachments/assets/cacfdde2-fe4e-423c-bc8a-2c3609fa5ed8" />

When a user fetches potential opponents, they are automatically added to the current season’s `participants` table via the [ParticipateService](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService.Shared/Services/ParticipateService.cs#L54).

<img width="937" alt="image" src="https://github.com/user-attachments/assets/74f36dc6-c22a-4f43-94e3-07f369f50b3d" />
<img width="714" alt="image" src="https://github.com/user-attachments/assets/5f209237-90ad-4993-9b8e-d7217e1b968f" />

---

## Battle Flow

To start a battle, the client must first obtain a **battle token** from ArenaService by calling the [/battle/token](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService/Controllers/BattleController.cs#L56) endpoint.  
This token is then embedded in the `memo` field of a [Battle action](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Arena/Battle.cs) and submitted to the Nine Chronicles blockchain.

### Battle Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant RestAPI
    participant Worker
    participant 9cChain
    participant Database

    User ->> Client: Requests battle
    Client ->> RestAPI: Requests battle token
    RestAPI ->> Client: Returns battle token
    Client ->> 9cChain: Sends Battle Action with token
    Client ->> RestAPI: Sends Transaction ID
    loop Polling
        Client ->> RestAPI: Checks battle status
        RestAPI -->> Client: In progress (retry after n seconds)
    end
    RestAPI ->> Worker: Sends Transaction ID
    Worker ->> 9cChain: Monitors transaction
    9cChain -->> Worker: Confirms block and provides result
    Worker ->> Database: Stores battle result
    Database -->> RestAPI: Battle result saved
    RestAPI ->> Client: Returns battle result
    Client ->> User: Displays battle result
```

ArenaService monitors this transaction using the [BattleTxTracker](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Worker/BattleTxTracker.cs).  
Once the transaction is confirmed, the tracker validates the token (e.g., checks for reuse, matching signer, etc.) and applies the score update.

<img width="931" alt="image" src="https://github.com/user-attachments/assets/252436a4-c0ff-428a-9abf-e78535b4c40c" />

---

## Ranking System

While battles ultimately update the `score` field in the database, **Redis SortedSets** are used to manage real-time rankings efficiently.

### Dual-Round Design

In Nine Chronicles Arena, if **round 1** is currently active, it is used for **opponent selection only**, and its ranking remains unchanged.  
All **score updates** are applied to **round 2** instead.

Redis holds ranking boards for **both the current and next round**, allowing the system to prepare in advance.

<img width="1520" alt="image" src="https://github.com/user-attachments/assets/ca597966-f2b5-4546-8ac4-e3d0cc9b4005" />

This logic is implemented in the [BattleProcessor](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService/Processor/BattleProcessor.cs#L398), where score changes are applied only to the next round's board.

### Preloading Rank Boards

To ensure ranking boards are available when a new round or season starts, two workers run periodically to preload and manage them:

- [PrepareRankingWorker](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Worker/PrepareRankingWorker.cs): Prepares boards for upcoming rounds/seasons  
- [RankingCopyWorker](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Worker/RankingCopyWorker.cs): Copies ranking data between rounds when needed

These workers help maintain a smooth Arena experience without downtime or delays during round transitions.