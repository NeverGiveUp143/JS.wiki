## Closure

A Closure is nothing but a function inside a function. In other words, one function enclosed another function and this is the reason why it is named Closure.

Example : In the below example, I should bind the name to the greet function and the greet function is passed as a prop to the library function which will be called by library with the current context

```
Problem statement 

function greet (name) {
    return `${this.greetMessage} ${name}`
}
 
function libraryCall (greeter) { // non mutable function
   return greeter.call({greetMessage : 'Welcome'})
}
console.log(libraryCall(greet))

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/f28bad2d-6234-4deb-a8d3-03167e03f328)

```

Solution 

function greetWrapper (name) { 
    return function greet () {
        return `${this.greetMessage} ${name}`
    }
}
const wrapperGreet = greetWrapper('venkatesh')
 
function libraryCall (greeter) { // non mutable function
   return greeter.call({greetMessage : 'Welcome'})
}
 
 
console.log(libraryCall(wrapperGreet))

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/81cce7ff-6987-4df4-886d-a0ebb0b81d8e)

In the above solution we used the closure concept by wrapping the greet function inside the greetWrapper . In this way we are not altering the process

The below Principles are Implemented using Closures 
1. Abstraction: Show what is necessary
2. Encapsulation: Hide the complexity
3. Inheritance: Parent-Child relationship
4. Polymorphism: Depending on the situation the object behaves differently

```
<html>
<head>
    <title>Encapsulation and Abstraction in JavaScript using Closure</title>
</head>
<body>
    <script>   
        function Employee() {
              //Declare methods and properties as private i.e. Encapsulation
              var _FirstName = "";
              var _LastName = "";
              var _EmployeeCode = "";

              var _AddEmployee = function(){
                   _Validate();
                   _DbConnection();
                   console.log("Employee Added into the Database");
              }

              var _Validate = function(){
                   console.log("Employee Validated");
              }

              var _DbConnection = function(){
                   console.log("Database Connection Successful");
              }

              //Abstraction: Show only what is necessary
              return {
                  FirstName : _FirstName,
                  LastName :  _LastName,
                  EmployeeCode: _EmployeeCode,
                  AddEmployee : _AddEmployee
              }
        };

        var Emp1 = new Employee();
        Emp1.FirstName = "Venkatesh";
        Emp1.LastName = "Kandregula";
        Emp1.EmployeeCode = "#136";
        Emp1.AddEmployee();
       
    </script>
</body>
</html>

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/2896e55a-de0a-427b-9f7c-0066e7c0502b)

```
<html>
<head>
    <title> Inheritance: Parent-Child relationship in JavaScript using Closure</title>
</head>
<body>
    <script>   
     function createShape() {
  // base object
  var color = "undefined";

  return {
    setColor: function (newColor) {
      color = newColor;
    },
    getColor: function () {
      return color;
    },
  };
}

function createCircle(radius) {
  // child object inheriting from createShape
  var shape = createShape();
  
  // additional properties
  var circleRadius = radius;
  var shapeColor = shape.getColor

  // override getColor method
 shape.getColor = function () {
    return "Circle Color: " + shapeColor(); // Access the original method
  };

  // public method (closure)
  shape.getRadius = function () {
    return "Circle Radius: " + circleRadius;
  };

  return shape;
}

var myCircle = createCircle(5);
myCircle.setColor("blue");
console.log(myCircle.getRadius()); // Outputs: 5
console.log(myCircle.getColor()); // Outputs: Circle Color: blue

    </script>
</body>
</html>
```
 ## Generator Functions
Generator functions in JavaScript are special types of functions that allow you to pause their execution and later resume it
Syntax:
```
function* simpleGenerator() {

    yield 1;

    yield 2;

    yield 3;

}
 
const generator = simpleGenerator();
 
console.log(generator.next()); // { value: 1, done: false }

console.log(generator.next()); // { value: 2, done: false }

console.log(generator.next()); // { value: 3, done: false }

console.log(generator.next()); // { value: undefined, done: true }

```
When a generator function is called, it returns an iterator, and the code inside the generator is only executed when the iterator's next() method is called
 