# How ArenaService Works
The Arena service is based on the battle logic in [Battle.cs](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Arena/Battle.cs) from the Nine Chronicles node.  
It determines the outcome of battles and provides features necessary for Arena progression, such as rankings and tickets.

# Postgresql and Redis
The database models can be found at [ArenaService.Shared/Models](https://github.com/planetarium/ArenaService/tree/main/ArenaService.Shared/Models).
The service uses PostgreSQL as its database. The schema diagram is shown below.
![diagram](https://github.com/user-attachments/assets/c1acc461-b023-430f-a3f7-b4dc6b5ae350)

Redis is used to cache the ranking board, the block index from the Nine Chronicles chain, and related ranking data.

## Season and Round
The Arena service uses Season and Round tables to define the start and end of each season and round.  
<img width="659" alt="image" src="https://github.com/user-attachments/assets/f721b842-1092-4e93-89d7-1722723872d2" />

As shown in the configuration, each season specifies the block range it spans, and rounds within a season are defined by fixed intervals.  
<img width="267" alt="image" src="https://github.com/user-attachments/assets/9e24d23b-b668-4a1b-a875-feec2be2d205" />

Each round has a defined start and end block and resets tickets at the beginning.

Once the season and round data are configured, the [CacheBlockTipWorker](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Worker/CacheBlockTipWorker.cs) periodically checks the block index of the Nine Chronicles chain and stores it in Redis.
While checking the block index, it also reads the season and round settings to determine and cache the current season and round indices.
<img width="1152" alt="image" src="https://github.com/user-attachments/assets/aefea6d3-0ecf-4f98-875d-6ce89eac9bc6" />  
As the worker runs, if the cached season or round changes, tickets are reset based on the new round. The ranking board in use also switches to match the current round.

<img width="955" alt="image" src="https://github.com/user-attachments/assets/b96e1560-ccac-495e-b49e-b3ba142098cd" />

## User and Participants
The Arena service requires both player information and authentication to participate in battles.
Each endpoint expects a JWT signed with a Nine Chronicles private key, verified by the [ES256KAuthenticationHandler](https://github.com/planetarium/ArenaService/blob/main/ArenaService/Auth/ES256KAuthenticationHandler.cs).

This token includes the avatar address, Nine Chronicles address, expiration time, and other metadata. (For more details, see [this discussion](https://github.com/planetarium/ArenaService/discussions/33).)

The client generates this JWT and registers the user by calling the [UserController](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService/Controllers/UserController.cs#L50) endpoint.
This registration request is sent each time the official client is launched, allowing the user data to be stored in the database.

<img width="914" alt="image" src="https://github.com/user-attachments/assets/cacfdde2-fe4e-423c-bc8a-2c3609fa5ed8" />

Once the user enters the Arena and fetches potential opponents, they are automatically registered as a participant in the current season.
See the [ParticipateService](https://github.com/planetarium/ArenaService/blob/6585355faeefba10af5e812db727dad47400ddfa/ArenaService.Shared/Services/ParticipateService.cs#L54) for details.
This request adds the previously registered user to the participants table.
<img width="937" alt="image" src="https://github.com/user-attachments/assets/74f36dc6-c22a-4f43-94e3-07f369f50b3d" />
<img width="714" alt="image" src="https://github.com/user-attachments/assets/5f209237-90ad-4993-9b8e-d7217e1b968f" />


<img width="931" alt="image" src="https://github.com/user-attachments/assets/252436a4-c0ff-428a-9abf-e78535b4c40c" />

