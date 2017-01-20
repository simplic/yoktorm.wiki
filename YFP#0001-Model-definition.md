#Topic

| Property | Value |
| ---      | ---       |
| Author | [SIMPLIC GmbH / Benedikt Eggers](https://simplic.biz)  |
| Date | 2017-01-20 |
| Number | YFP #0001 |

#The aim

The aim of this proposals deals with the way of defining models which are used by yoktorm. The aim is, to write as less
code as possible to define everything that is required for a model which can be used by yoktorm.

#Possible side effects

There should be no sideeffects, because the aim is to make it as simple as possible to write model definitions
and to be as fast as possible on execution time.

#Implementation description

# Usage

To declare a model definition a simple interface must be written. For example:

```csharp
public interface IBook
{
    string Title { get; set; }
    string Author { get; set; }
}
```

#References to other YPFs

- Register model definition in a yoktorm database context.