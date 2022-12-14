# Weknow Cypher Builder Documentation  
[![Build & Deploy NuGet](https://github.com/weknow-network/Weknow.Cypher.Builder/actions/workflows/Deploy.yml/badge.svg)](https://github.com/weknow-network/Weknow.Cypher.Builder/actions/workflows/Deploy.yml)

## Goals
Cypher Builder aim to be developer friendly library for cypher query.
It bring as match intellisense & cypher correction as it can while keeping the Cypher expression readable and well documented.  

When this library evolve over time, we consider:
- Source code generation which will provide a type-safe parameters 
- Analyzer which will recommend best practice

## Samples

```cs
var n = Variables.Create();
var Id = Parameters.Create();
CypherCommand cypher = _(() => Match(N(n, Person & Manager, new { Id }))
                        .Return(n));
```
Produce: 
```cypher
MATCH (n:Person:Manager {{ Id: $Id }}) RETURN n
```

---

```cs
var items = Parameters.Create();
var n = Variables.Create();
var map = Variables.Create<Foo>();

CypherCommand cypher = _(() =>
                        Unwind(items, map,
                        Merge(N(n, Person, new { map.__.Id, map.__.Name }))
                        .OnCreateSet(n, map)
                        .Return(n)),
                        cfg => cfg.Naming.Convention = CypherNamingConvention.SCREAMING_CASE);

```
Produce: 
```cypher
UNWIND $items AS map
MERGE (n:me1.Member.Name {{ Id: map.Id, Name: map.Name }})
  ON CREATE SET n = map
RETURN n
```

> Note: *The label `Person` become `me1.Member.Name` because of the `SCREAMING_CASE` convention*

## GraphDb Client

```cs
[Dictionaryable(Flavor = Flavor.Neo4j)]
private partial record Person(string name, int age);

var map = Parameters.Create<Person>();
CypherCommand cypher = _(user =>
                        Create(N(user, Person, map))
                        .Return(user));

CypherParameters prms = cypher.Parameters;
prms = prms.AddOrUpdate(nameof(map), new Person("mike", 42));
await _graphDB.RunAsync(cypher, prms);
```

> Node: [Dictionaryable] is using [Weknow.Mapping.Generation.SrcGen](https://www.nuget.org/packages/Weknow.Mapping.Generation.SrcGen) in order to generate serialization code out of `record Person`.

## Conventions

Cypher Builder support convention, which can help to standardize the Cypher repository.

For example, you can use an Ambient Label to introduce the deployment environment 
for safe deletion of nodes related to a specific environment.

1. Define the configuration

```cs
protected Action<CypherConfig> CONFIGURATION = cfg =>
{
    cfg.AmbientLabels.Add($"{env}_ENV");
};
```
2. Execute Queries
 
```cs
CypherConfig.Scope.Value = CONFIGURATION;

var map = Parameters.Create<Person>();
CypherCommand cypher = _(user =>
                        Create(N(user, Person, map))
                        .Return(user));

CypherParameters prms = cypher.Parameters;
prms = prms.AddOrUpdate(nameof(map), new Person("mike", 42));
await _graphDB.RunAsync(cypher, prms);
```

3. Clear the environment's data

```cs
CypherCommand cypher = _(n =>
                        Match(N(n, Person))
                        .DetachDelete(n),
                        CONFIGURATION);
var res = await _graphDB.RunAsync(cypher);
```
