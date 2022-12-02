## [Cypher Variable](https://neo4j.com/docs/cypher-manual/current/syntax/variables/) can be declares in to ways:

- ### Inline
  ```cs
  CypherCommand cypher = _(n => m => 
                           Match(N(n) > N(m))
                           .Return(m));
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n)-->(m) RETURN m
  ```

- ### Reusable  
  You can reuse the variable by declaring it outside of the statement.
  ```cs
  var (n, m) = Variables.CreateMulti();
  CypherCommand cypher = _(() => 
                           Match(N(n) > N(m))
                           .Return(m));
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n)-->(m) RETURN m
  ```

## [Parameters](https://neo4j.com/docs/cypher-manual/current/syntax/parameters/)
can be declared explicitly, out of a variable, or automatically via value assignment.  
Either way, it will be available via CypherCommand.Parameters

- ### Explicit

  ```cs
  var (Id, Name) = Parameters.CreateMulti();
  CypherCommand cypher = _(n => Create(N(n, Person, new { Id, Name})));

  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(Foo.Id), "Hello")
                   .AddOrUpdate(nameof(Foo.Name), "World");

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);
  ``` 
  
  Produce:
 
  ```cypher
  CREATE (n:Person { Id: $Id, Name: $Name })
  ```

- ### Via variable

  ```cs
  var n = Variables.Create<Foo>();
  CypherCommand cypher = _(() => Create(N(n, Person, new { n.Prm._.Id, n.Prm._.Name })));

  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(Foo.Id), "Hello")
                   .AddOrUpdate(nameof(Foo.Name), "World");

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);

  ``` 
  
  Produce:
 
  ```cypher
  CREATE (n:Person { Id: $Id, Name: $Name })
  ```
  - #### Inline variable  
    You can do it with inline variables, but it will be verbose.

    ```cs
    CypherCommand cypher = _(n => Create(N(n, Person, new { n.Prm._<Foo>().Id, n.Prm._<Foo>().Name })));

    var prms = cypher.Parameters
                     .AddOrUpdate(nameof(Foo.Id), "Hello")
                     .AddOrUpdate(nameof(Foo.Name), "World");

    IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);

    ``` 
  
    Produce:
 
    ```cypher
    CREATE (n:Person { Id: $Id, Name: $Name })
    ```

### Object
Passing object to a parameter.
Add a reference to [Weknow.Mapping.Generation.SrcGen](https://www.nuget.org/packages/Weknow.Mapping.Generation.SrcGen) and  
use [`[Dictionaryable]`](https://github.com/weknow-network/Weknow.Mapping.Generation) attribute on the type you wish passing to the parameter.
It will generate code for serialization on the type.

```cs
public static ILabel Person => throw new NotImplementedException();

[Dictionaryable(Flavor = Flavor.Neo4j)]
public partial record PersonEntity(int Id, string Name);
```

- #### Via Variable  

  ```cs
  var n = Variables.Create<PersonEntity>();
  CypherCommand cypher = _(() =>
                            Match(N(n, Person, new { n.__.Id })) // [n.__.Id] will result in 'n.Id' instead of only 'Id' in the case of [n._.Id]
                            .SetPlus(n, n.Prm));

  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(n), new PersonEntity(600, "Nora"));

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n:Person {{ Id: n.Id }}) 
    SET n += $n
  ```

- #### Define as a Parameter  
  In this case, it might be better to use the previous example because it except a single object variable.

  ```cs
  var p = Parameters.Create<PersonEntity>();
  CypherCommand cypher = _(n =>
                            Match(N(n, Person, new { p._.Id }))
                            .SetPlus(n, p));

  // produce 2 parameters for this query (p & Id)
  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(Person.Id), 517)
                   .AddOrUpdate(nameof(p), new PersonEntity(600, "Nora"));

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n:Person {{ Id: $Id }}) 
    SET n += $p
  ```

- #### Via Variable (inline)  

  ```cs
  CypherCommand cypher = _(n =>
                            Match(N(n, Person, new { n.__<PersonEntity>().Id }))
                            .SetPlus(n, n.Prm));

  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(n), new PersonEntity(600, "Nora"));

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n:Person {{ Id: n.Id }}) 
    SET n += $n
  ```

### Collection
Passing collection to a parameter


  ```cs
  var items = Parameters.Create();
  var item = Variables.Create<PersonEntity>();

  CypherCommand cypher = _(n =>
                            Unwind(items, item,
                            Match(N(n, Person, new { item.__.Id }))
                            .SetPlus(n, item)));

  var input = Enumerable.Range(0, 10)
                                .Select(i => new PersonEntity(i, $"Name {i}"))
                                .ToArray();
  var prms = cypher.Parameters
                   .AddRangeOrUpdate(nameof(items), input )

  IGraphDBResponse response = await _graphDB.RunAsync(cypher, prms);
  ``` 
  
  Produce:
 
  ```cypher
  UNWIND $items AS map
  MATCH (n:Person { Id: item.Id })
  SET n += item
  ```