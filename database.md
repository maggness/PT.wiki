# De database

De structuur van mongoDB zit zo in elkaar:
Cluster > Database > Collection

### Ingevulde Collection
| Table | Type | Value |
| --- | --- | --- |
| _id | ObjectId | Id mongodb |
| name | string | Destiny 2 |
| genre| string | MMO |

Je kan mongoDB werkend krijgen door de documentatie te volgen: [Documentatie](https://docs.mongodb.com/guides/server/drivers/)

Hier log je in, maak je een cluster en een collection.

Dan moet je de URI nemen en die gebruiken in je applicatie. [In mijn readme](https://github.com/maggness/PT#the-database) kan je er meer over lezen