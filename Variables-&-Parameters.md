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
