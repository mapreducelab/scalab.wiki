# Traits/Abstract Classes

## Common features:

* Traits or abstract classes do not have the constructors
* They both can not be instantiated (no need to perform NEW operation) during the referencing  
 
## Difference:
* Class or Abstract Class can only has one super class
* Class or Abstract Class can extends multiple traits (extends trait1 with trait2 and etc...) or traits and abstract class (extends traits1 with abstract_class1 and etc..)
* Abstract classes can be ported and called in Java, Traits can not be ported in Java
* Abstract classes can have the contract parameters and type parameters while traits can only have the type parameters

-- What is construction? Constructor is the class body

Traits should be used for the designing/addition the functionality and abstract classes should be used for the independent meaning

Please refer to the traits_example in the **scalab **module.

### the example of execution from the command line:

**$scalac ./traits_example.scala**  -- will compile the scala code

**$scala ./traits_example.scala**  -- will run the scala code

Output:

train is stopped
car started
car is started
car is stopped

