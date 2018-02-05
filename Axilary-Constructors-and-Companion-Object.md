Sometimes we need to use additional constructor. For instance when we need to use the default values or some class parameters are unknown. This can be achieve by implementing the `Axilary ` constructors.
The axilary constructors can have one, multiple, zero or mixture arguments.
* We can define one or more axilary constructors to the class to give consumers of the class different way to create object instances.
* The axilary constructors can be defined as method inside the class with the name `this`
* We can define multiple axilary constructors but they should have different signatures, i.e. parameter list
* Also each constructor must call one of the previously defined constructor

You can have the same name for the class and object declaration. This type of objects are called - companion objects.
Companion object contain already instantiated fields.
They used to declare the constants or types which are common for all the objects. We can associate it to the static blocks in Java. These static fields we put in one object `CompaionObject `(please refer to the code example).
This is also called a `singleton `object since it's created only once. You do not need to re-create it and new parameter is not available in reference to this object:

` def this(customerID: String, customerTemperature: Int)  {`

     this(10, Customers.defaultCustomerName, Customers.defaultCustomerYOB, customerTemperature)

  `}`

### Companion Object

`object Customers{`

  `var defaultCustomerName ="Vasya Eremenko"`

  `var defaultCustomerYOB = "1910"`

  `}`

[_to compile and execute scala classes_](https://scala-lang.org/documentation/your-first-lines-of-scala.html)

`$ scalac -d target/classes src/main/scala/CompanionObject.scala`

`$ scala -cp target/classes CompanionObject`

### Output

`Constructor begins`

`still inside contsructor`

`Customer Info => 10,Liza Korotkaya, 1975`

`(Your temperature is ,98)`

`Constructor begins`

`still inside contsructor`

`Customer Info => 11,Vasya Eremenko, 1910`

`(Your temperature is ,92)`




