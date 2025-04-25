# How ArenaService Works
The Arena service is based on the battle logic in [Battle.cs](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Arena/Battle.cs) from the Nine Chronicles node.  
It determines the outcome of battles and provides features necessary for Arena progression, such as rankings and tickets.

# Database
The database models can be found at [ArenaService.Shared/Models](https://github.com/planetarium/ArenaService/tree/main/ArenaService.Shared/Models).
The service uses PostgreSQL as its database. The schema diagram is shown below.
![diagram](https://github.com/user-attachments/assets/c1acc461-b023-430f-a3f7-b4dc6b5ae350)
