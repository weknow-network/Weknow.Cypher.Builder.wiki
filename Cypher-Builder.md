C# abstraction of the [Cypher](https://neo4j.com/docs/cypher-manual/current/) language.

## Motivation

- Code Analyzer & Code recommendation
- IntelliSense
- compose into higher level abstraction (pattern implementation)

## Getting started

[Install](https://www.nuget.org/packages/Weknow.Cypher.Builder): 
```bash
dotnet add package Weknow.Cypher.Builder
```
Create entity class/record.

```cs
[Dictionaryable(Flavor = Flavor.Neo4j)]
private partial record Person(string name, int age);
```

> Node: [`[Dictionaryable]`](https://github.com/weknow-network/Weknow.Mapping.Generation) is using [Weknow.Mapping.Generation.SrcGen](https://www.nuget.org/packages/Weknow.Mapping.Generation.SrcGen) in order to generate serialization code out of `record Person`.

Write a Cypher query.

```cs
var map = Parameters.Create<PersonEntity>();

CypherCommand cypher = _(user =>
                        Create(N(user, Person, map)));
````
> Produce: `CREATE (user:Person $map)`

In order to execute the query, you can use [GraphDb Client](GraphDB-Client).

```cs
var (items, Date) = Parameters.CreateMulti();
CypherParameters prms = cypher.Parameters
                              .AddOrUpdate(nameof(map), new Person("Nina", 76));
await _graphDB.RunAsync(cypher, prms);
```

## Samples

```cs
CypherCommand cypher = _(map => n => m =>
                        Unwind(items, map,
                        Merge(N(n, Person, new { map.__<Foo>().Id }) - 
                                R[By] > 
                                N(m, Maintainer,
                                        new { m.Prm._<Foo>().Id , Date }))),
                        cfg => cfg.Naming.Convention = CypherNamingConvention.SCREAMING_CASE);
```

Produce:

```cypher
UNWIND $items AS map
  MERGE (n:PERSON {{ Id: map.Id }})-[:By]->(m:MAINTAINER {{ Id: $Id, Date: $Date }})
```

### Reuse query parts

```cs
var (items, Id, Date) = Parameters.CreateMulti();
var map = Variables.Create<Foo>();
var (n, m) = Variables.CreateMulti();

// Patterns can be reused on multiple queries
var pattern = Reuse(() => R[By] > N(m, Maintainer, new { Id, Date }));

CypherCommand cypher = _(() =>
                        Unwind(items, map,
                        Merge(N(n, Person, new { map.__.Id }) - pattern)),
                        cfg => cfg.Naming.Convention = CypherNamingConvention.SCREAMING_CASE);
```

Produce:

```cypher
UNWIND $items AS map
  MERGE (n:PERSON {{ Id: map.Id }})-[:By]->(m:MAINTAINER {{ Id: $Id, Date: $Date }})
```

