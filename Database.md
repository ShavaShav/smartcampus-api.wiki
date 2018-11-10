We are using a NoSQL graph database called [Neo4J](https://neo4j.com/) to store data. Graphs are a natural way to express social networks.

# Initialization

You can use a local instance, remote instance, or both:

### Local instance

[Install Neo4j Desktop](https://neo4j.com/download/)

Add a new graph, and start it. The bolt server should default to localhost:7687, but you may need to update .env (root of project) with your username/password.

**NOTE**: Neo4j Desktop provides Enterprise edition for free, so we can set `NEO4J_ENTERPRISE=true`. Careful though, CI testing (and most likely production) will happen on the Community edition where constraints such as EXISTS are unavailable.

<a href="https://ibb.co/mCRjCq"><img src="https://preview.ibb.co/fHURQA/overview.png" alt="overview" border="0"></a>
>  Overview screen of Neo4J desktop with two graphs

<a href="https://ibb.co/d75NyV"><img src="https://preview.ibb.co/kw2PCq/browser.png" alt="browser" border="0"></a>
> Browser with a few nodes in database


### Remote instance

[GrapheneDB](https://graphenedb.com/) provides sandbox Neo4j databases. 
Create an account, and select a free database plan.
Name the database, and select the latest version of Neo4J Community.

Enter a username, and note the password.

Note the "bolt" address. Ex: 
`bolt://hobby-des47fqekhg4wghad.dbs.graphenedb.com:55421`

Replace the contents in .env (at root of project). For example:
```
NEO4J_PROTOCOL=bolt
NEO4J_HOST=hobby-des47fqekhg4wghad.dbs.graphenedb.com
NEO4J_PORT=55421
NEO4J_USERNAME=database-username
NEO4J_PASSWORD=h.F43dfkhjers8798.09df2hjdigf304
NEO4J_ENTERPRISE=false
```

---

Regardless of which you choose, run `npm run schema` to set up the database schema. This sets up the constraints such as required fields for nodes.
You'll probably need to drop and re-install the schema if you change it. Run `npm run schema -- drop` to drop.

You might want to repeat the process to make a "Testing" graph. Then switch between them depending on whether your developing or testing.


## Neode

We use an npm package called Neode for easily interacting with the database. It provides modeling and data access methods. You can still use Neo4J **cypher ** language by calling the cypher() command on a Neode instance. Warning: Neode is a work in progress, so there may be bugs and features lacking. See https://github.com/adam-cowley/neode

## Common cypher commands:

### Clear database

```
MATCH (n) DETACH DELETE n
```

### Delete all nodes with a given label and their relationships

```
MATCH (n:Label) DETACH DELETE n
```

### Removing specific relationships

Below example shows how to delete all 'LIKES' relationships for user with email 'test@test.ca':
```
MATCH (a:User {email: "test@test.ca"})-[r:LIKES]-() DELETE r
```