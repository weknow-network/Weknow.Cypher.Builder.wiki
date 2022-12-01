Graph query abstraction, which uses Cypher Builder as its Cypher container.

## Getting Started

### Use Neo4j:  
- [**Weknow.GraphDbClient.Redis:**](https://www.nuget.org/packages/Weknow.GraphDbClient.Redis) Client implementation for Redis Graph (Not implementes yet).  
  `dotnet add package Weknow.GraphDbClient.Redis`

### Use Redis Graph (not implemented yet):  
- [**Weknow.GraphDbClient.Neo4j:**](https://www.nuget.org/packages/Weknow.GraphDbClient.Neo4j) Client implementation for Neo4j.  
  `dotnet add package Weknow.GraphDbClient.Neo4j`

### Abstraction:

#### Steps

1. Define a schema

```cs
public ILabel Person => throw new NotImplementedException();
public IType Follow => throw new NotImplementedException();
```
> Yes, we believe in schema 😃

2. Create entity class/record.

```cs
[Dictionaryable(Flavor = Flavor.Neo4j)]
private partial record Person(string name, int age);
```

> Node: [`[Dictionaryable]`](https://github.com/weknow-network/Weknow.Mapping.Generation) is using [Weknow.Mapping.Generation.SrcGen](https://www.nuget.org/packages/Weknow.Mapping.Generation.SrcGen) in order to generate serialization code out of `record Person`.

3. Write a Cypher query.

```cs
var map = Parameters.Create<PersonEntity>();

CypherCommand cypher = _(user =>
                        Create(N(user, Person, map)));
````
> Produce: `CREATE (user:Person $map)`

4. To execute the query, you can use [GraphDb Client](GraphDB-Client).

```cs
CypherParameters prms = cypher.Parameters
                              .AddOrUpdate(nameof(map), new Person("Nina", 76));
await _graphDB.RunAsync(cypher, prms);
```

### Get Data

```cs
CypherCommand query = _(user =>
                        Match(N(user, Person))
                        .Return(user));
IGraphDBResponse response = await _graphDB.RunAsync(query);
var result = await response.GetAsync<PersonEntity>(nameof(user));
```
