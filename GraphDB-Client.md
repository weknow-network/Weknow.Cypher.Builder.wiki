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

---

A Complex query:

```cs
var (n, m) = Variables.CreateMulti<PersonEntity>();
var name = Parameters.Create<string>();
CypherCommand cypher = _(() =>
                        Match(N(n, new { name = name }) > N(m))
                        .Return(n._.name, m));


CypherParameters prms = cypher.Parameters
                                .AddOrUpdate(nameof(name), ALICE);

IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);

var alice = await response.GetAsync<string>(nameof(n), nameof(n._.name));
var mike = await response.GetAsync<PersonEntity>(nameof(m));
```

---

```cs
CypherCommand cypher = _(() =>
                        Match(N(n, Person))
                        .Where(Exists(() => Match(N(n) > N(m))
                                            .Where(n._.age == m._.age)))
                        .Return(n));

IGraphDBResponse response = await _graphDB.RunAsync(cypher);

IAsyncEnumerable<PersonEntity> data = response.GetRangeAsync<PersonEntity>(nameof(n));
var people = await data.ToArrayAsync();
// or
await foreach (var entity in data)
{
    // entity.age
}
```

---

```cs
var (n, m) = Variables.CreateMulti<PersonEntity>();
CypherCommand cypher = _(r =>
                        OptionalMatch(N(m) - R[r] > N(n))
                        .Return(m._.name, n._.name, r.type()));


CypherParameters prms = cypher.Parameters 
                                .AddOrUpdate(nameof(n._.name), ALICE);

IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);

var left = await response.GetRangeAsync<string>(nameof(m), nameof(m._.name)).ToArrayAsync();
var right = await response.GetRangeAsync<string>(nameof(n), nameof(n._.name)).ToArrayAsync();
var rel = await response.GetRangeAsync<string>("type(r)").ToArrayAsync();
```

---

```cs
var users = Parameters.Create<PersonEntity>();
CypherCommand cypher = _(user => map =>
                        Unwind(users, map,
                                Create(N(user, Person))
                                .Set(user, map)));

var usersInput = new PersonEntity[] {...};
CypherParameters prms = cypher.Parameters 
                              .AddRangeOrUpdate(nameof(users), usersInput );
await _graphDB.RunAsync(cypher, prms);
```