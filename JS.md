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


## JavaScript Console Object

1.**console.assert() Method: ** 

The Console.Assert() method in JavaScript is used to write an error message to the console if an assertion fails. If an assertion is true, it will print nothing.

```
<html>
<head>
    <title>JavaScript console assert() method example</title>
</head>
<body>
    <script>
        //sample code1
        function test() {
            a = -10;
            window.console.assert(a === -10, "a is not equal to -10"); //true
            console.assert(a >= 0, 'a is negative') //false
        }
        test();

        //sample code2
        let x = 1;
        let y = 2;
        console.assert(x + y == 11, "x+y is not equal to 11 'false'"); //false

        //sample code3
        /*truthy value, nothing will be logged
         */
        console.assert(1, '1 is falsy value');
        console.assert(true, 'true is falsy value');
        console.assert('hello javascript', 'hello JavaScript is a falsy value');

        /*falsy value, assertion failed error logged
         */
        console.assert(0, '0 is falsy value');
        console.assert(false, 'false is falsy value');
        console.assert('', 'an empty string is a falsy value');
        console.assert(null, 'null is a falsy value');
        console.assert(undefined, 'undefined is a falsy value');
        console.assert(NaN, 'NAN is a falsy value');
    </script>
</body>
</html>

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/0a33c259-c91c-40f4-bd4b-90f23de2916b)

2.**console.clear() Method**

The Console.Clear() method is used to clear the console history. In other words, this method removes previously printed messages. After clearing the console this method writes “Console was cleared” in the console.

Syntax: console.clear()

```
<html>
<head>
    <title>JavaScript console clear() method example</title>
</head>
<body>
    <script>
        console.log("JavaScript Console clear method demo.")
        console.clear();
    </script>
</body>
</html>

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/cae62e44-e0e4-4981-85ef-b2555f0b276e)

3.**console.count() Method**

Syntax: console.count(label)

Parameters:
label – This is an optional parameter. A string value is supplied as a label, count() method will count the number of times it has been invoked with that label. If no label is specified, the count() method displays the count with the default label. The label “Default” is used as a default value.


```

<html>
<head>
    <title>JavaScript console count() method example</title>
</head>
<body>
    <script>
        //sample code1
        console.count('Hello World');
        console.count('Hello World');

        //sample code2
        console.count();
        console.count();
        console.count();

        //sample code3
        for (let i = 0; i < 5; i++) {
            console.count(i);
        }
    </script>
</body>
</html>

```

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/42b3c477-d49c-4615-ae76-63010799c94f)

4. **console.countReset() Method**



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
 