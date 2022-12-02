## [Cypher Variable](https://neo4j.com/docs/cypher-manual/current/syntax/variables/) can be declares in to ways:

- Inline
  ```cs
  CypherCommand cypher = _(n => m => 
                           Match(N(n) > N(m))
                           .Return(m));
  ``` 
  
  Produce:
 
  ```cypher
  MATCH (n)-->(m) RETURN m
  ```

- Reusable  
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

- Explicit
  ```cs
  var (PropA, PropB) = Parameters.CreateMulti();
  CypherCommand cypher = _(n => Create(N(n, Person, new { PropA, PropB })));
  var prms = cypher.Parameters
                   .AddOrUpdate(nameof(PropA), "Hello")
                   .AddOrUpdate(nameof(PropB), "World");
  ``` 
  
  Produce:
 
  ```cypher
  CREATE (n:Person { PropA: $PropA, PropB: $PropB })
  ```