# Traits/Abstract Classes

## Common features:

* Traits or abstract classes do not have the constructors
* They both can not be instantiated (no need to perform NEW operation) during the referencing. They can consist both abstract and non-abstract methods and abstract fields
 
## Difference:
* Class or Abstract Class can only has one super class
* Class or Abstract Class can extends multiple traits (extends trait1 with trait2 and etc...) or traits and abstract class (extends traits1 with abstract_class1 and etc..)
* Abstract classes can be ported and called in Java, Traits can not be ported in Java
* Abstract classes can have the contractor parameters and type parameters while traits can only have the type parameters.

The following declaration is invalid:

`trait t (val id: int) {`
`...`
`}`

While the abstract class can accept the constructor parameter 

`abstract class AC (val id: int) {`
`...`
`}`

-- What is construction? Constructor is the class body

It's recommended to use traits to implement base behaivor since class can only extends single abstract class but implement multiple traits.
Traits should be used for the designing/addition the functionality and abstract classes should be used for the independent meaning.
Traits are similar to Java interfaces but in traits we can have default implementation.
Traits are needed to indirectly achieve multiple inheritance.
Regular classes are needed for the object creation.

Please refer to the traits_example in the **scalab **module.

### the example of execution from the command line:

`$scalac ./traits_example.scala`  -- will compile the scala code

`$scala ./traits_example.scala`  -- will run the scala code

### Output

`train is stopped`

`car started`

`car is started`

`car is stopped`

If you are extending more than one traits and each trait has the same method, then Scala compiler will choose only last extended method. The _override_ word should be used if the subsequent trait or class uses the same method name.
If we do not have default implementation in trait then the _override_ key word is not needed.

Please refer to the _MultipleTraitsExtension_ example

### Example of execution:

`$scala MultipleTraitsExtension.scala`


Output

`this is trait 3`


Please refer to the example of _TraitLimitationByInheritance _ to understand the trait limitation extension.
There are some code with explanation which intentionally are commented out. You should un-comment the code in order to reproduce the compilation error.

### Example of execution:

`$ scala TraitLimitationByInheritance.scala`

 Output

`Don't forgot to drink plenty of water`

`Sleep at least 8 hours in a day!!!`






