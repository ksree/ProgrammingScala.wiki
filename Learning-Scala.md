

**# Case class** dosnt have body.
- It creates immutable constructors. Compiler automatically generates methods like toString, equals and hashCode.
- Compiler also create a companion object(Singleton) of the same name. 
- Companion object will have several methods added. One of them is apply method.apply method is a factory for creating the object. Or its the way of defining factory method for a class.
- When function return a Unit , its side-effecting. 
    

Higher order function. Function that takes function as arg.

Options is a type that dosnt hold another type.

**## **Partial Functions ****
Partial functions takes an argument of type any and returns a Unit.
PartialFunction[ Any, Unit]
Partial functions only contains case class, which do pattern matching on the messages passed to the function.
`    def receive = { `
        `case first_pattern = > first_pattern_expressions   `
        `case second_pattern = > second_pattern_expressions   `
    `}`


### ## Asynchronous messages
! is an asynchronous message. 
`sender ! Response( s" ShapesDrawingActor: $ s drawn")   '  // This is infix notion , because operator ! is between object and message
'sender.!( Response( s" ShapesDrawingActor: $ s drawn"))  `

Traits.
Partial functions
Seq, maps,

#### #########  OPTIONS 
Options is a abstract class, with two implementations. Some and None.

///////In scala package name dosnt need to match the directory structure