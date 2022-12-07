The internal implementation relay on declarative phrases which include the phrase signature and formatting declaration,  
Which will be evaluate by Visitor (pattern) in order to conduct Cypher query.
We use this technique in order to accelerate time of implementation for new phrase. 

For example:
``` csharp
[Cypher("MATCH $0")]
PD Match(IPattern p)
```

Parsing language definition:
## '$' indicate place-holder for drill down to visit an argument  
> you can place text before and after the place-holder.  
> for example: 
``` csharp
[Cypher("MATCH $0")]
PD Match(IPattern p)
```
> Will write 'MATCH ' and then visit the first argument (which is the only one in this case) 

## 's' & 'p' indicates singular & plural  
> This framework support plurality when needed.  
> For example:
``` csharp
[Cypher(@"UNWIND \$$0 AS $s0")]
public static PD Unwind(IVar items)
```
> This formatting will conduct 'UNWIND $' visit by the first argument.  
> Then ' AS ' visit by the first argument again but format it via singular strategy

## '&' sets the method into the context 
When done you can ask about it.
`"$0\r\n\tON CREATE &SET +01$2"`
will be available at:
```cs
private string? EqualPattern()
{
    return _methodExpr.Value?.Method.Name switch
    {
        nameof(CypherExtensions.Set) => " = ",
        nameof(CypherExtensions.Where) => " = ",
        nameof(CypherExtensions.OnCreateSet) => " = ",
        nameof(CypherExtensions.OnMatchSet) => " = ",
        nameof(CypherExtensions.When) => " = ",
        nameof(ICypher.Rgx) => " =~ ",
        _ => null,
    };
}

```