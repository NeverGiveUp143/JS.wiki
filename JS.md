
## JavaScript Hoisting
Hoisting is a behavior in JavaScript where variable and function declarations are moved to the top of their containing scope during the compilation phase. This means that you can use a variable or function before it is declared in your code. However, it's important to note that only the declarations are hoisted, not the initializations.

### Variable Hoisting:
    console.log(x); // undefined
    var x = 5;
    console.log(x); // 5 

    console.log(y); // Reference Error: Cannot access 'y' before initialization
    let y = 10;
    console.log(y); // 10
   
   Variables declared with let and const are also hoisted to the top of their scope, but they are not initialized until their actual declaration. Attempting to access them before the declaration results in a 'Reference Error'.

### Function Hoisting:
    foo(); // "Hello, I'm foo!"
    function foo() {
      console.log("Hello, I'm foo!");
    }

    bar(); // Type Error: bar is not a function
    var bar = function() {
     console.log("Hello, I'm bar!");
    };
 The variable bar is hoisted, but since it is initialized with a function expression, the actual assignment is not hoisted, resulting in a Type Error when trying to call bar before its initialization.

# JavaScript Events

In JavaScript, events are actions or occurrences that happen in the browser, such as a user clicking a button, pressing a key, resizing the window, or the page finishing loading. Handling events is a fundamental part of web development, and JavaScript provides a way to respond to these events by attaching event listeners to HTML elements.

## 1.Event Types:

### User Interface Events:
* click: Triggered when a mouse button is clicked.
* dblclick: Triggered when a mouse button is double-clicked.
* mousedown, mouseup: Triggered when a mouse button is pressed or released.
* mousemove: Triggered when the mouse pointer is moved.
* keydown, keyup: Triggered when a key on the keyboard is pressed or released.
* submit: Triggered when a form is submitted.
### Focus Events:
* focus, blur: Triggered when an element gains or loses focus.
### Form Events:
input, change: Triggered when the value of an input or select element changes.
### Window Events:
load: Triggered when the page has finished loading.
resize: Triggered when the window is resized.

## 2.Event Handling:
To handle events, you can use the addEventListener method to attach a function (event handler) to an HTML element. The event handler will be executed when the specified event occurs.

 Example: Adding a click event listener to a button

     ```
     const button = document.getElementById('button1');
     button.addEventListener('click', function() {
           console.log('Button clicked!');
     });

    ```

## 3.Event Object:
When an event occurs, an event object is automatically created and passed to the event handler. This object contains information about the event, such as the type of event, the target element, and any additional data.

   Example: Accessing the event object in a click event handler

       ```
        const button = document.getElementById('button2');
        button.addEventListener('click', function(event) {
           console.log('Button clicked!');
           console.log('Event type:', event.type);
           console.log('Target element:', event.target);
        });

       ```

## Event Propagation:
Events in the DOM tree can propagate in two phases: capturing phase and bubbling phase. You can control this flow using the addEventListener method's third parameter (useCapture). By default, it's set to false, which means events follow the bubbling phase.

  ### 1.Event Bubbling:
   In the bubbling phase, an event starts from the target element that triggered the event and bubbles up the DOM hierarchy.
   The event first triggers on the target element, then on its parent, and so on, until it reaches the root of the document.
   Bubbling is the default behavior for most events in the DOM.

  Example: Bubbling phase
      ```
      const parentElement = document.getElementById('parentElement');

      parentElement.addEventListener('click', function() {
         console.log('Parent element clicked!');
      });

      const childElement = document.getElementById('childElement');

      childElement.addEventListener('click', function() {
          console.log('Child element clicked!');
      });
    ```
    
  ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/844027bc-eec3-4dfd-9fbd-2bba1e71e419)

   
 ### 2.Event Capturing:
 In the capturing phase, the event starts from the root of the document and travels down the DOM hierarchy to the target element.
 This phase is less common but can be useful in certain scenarios.
 
  Example: Capturing phase
   ```
      const parentElement = document.getElementById('parentElement');

      parentElement.addEventListener('click', function() {
            console.log('Parent element clicked!');
       }, true); // Set to true to use the capturing phase

      const childElement = document.getElementById('childElement');

      childElement.addEventListener('click', function() {
              console.log('Child element clicked!');
      });

   ```
 ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/08e5e234-d094-4284-a291-e0b6f6cd0f55)

## Stop Propagation
   The 'stopPropagation' method in JavaScript is used to prevent the further propagation of an event through the capturing or bubbling phases. This can be useful when you have nested elements with event listeners, and you want to stop the event from reaching parent or sibling elements.
   
   ```
   <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Event Stop Propagation Example</title>
</head>
<body>

  <div id="outer" style="border: 2px solid blue; padding: 10px;">
    <p id="inner" style="border: 2px solid red; padding: 10px;">Click me!</p>
  </div>

  <script>
    // Adding click event listener to the inner element
    const innerElement = document.getElementById('inner');
    innerElement.addEventListener('click', function(event) {
      console.log('Inner element clicked!');
      event.stopPropagation(); // Stops the event from propagating further
    });

    // Adding click event listener to the outer element
    const outerElement = document.getElementById('outer');
    outerElement.addEventListener('click', function() {
      console.log('Outer element clicked!');
    });
  </script>

</body>
</html>

  ```
[event stop propagation.webm](https://github.com/NeverGiveUp143/JS/assets/112794374/979acbc1-7fdd-455a-8e17-b1210e9f5945)

default behavior of events without stop propagation 

[Default behavior of events without stop propagation.webm](https://github.com/NeverGiveUp143/JS/assets/112794374/c8afb899-095d-4b5b-a95e-510fd7a0ae67)

## Difference between stopPropagation() and preventDefault()

### 1.stopPropagation():
The stopPropagation() method is used to stop the event from propagating through the DOM tree, either in the capturing or bubbling phase.
It prevents the event from reaching any other event listeners on the same element or any ancestor or descendant elements.
This method does not affect the default action associated with the event.

### 2.preventDefault():
The preventDefault() method is used to prevent the browser's default behavior associated with the event.
For example, if you have a link (<a> element) and you want to prevent it from navigating to a new page when clicked, you can use preventDefault().

# JavaScript this keyword
In JavaScript, the this keyword is a special keyword that refers to the current context, or the object that the function is a method of, or the object that is currently being referred to. The behavior of this depends on how a function is called.

### 1.Global Context:
If this is used outside of any function or method, it refers to the global object. In a web browser, the global object is usually the window object.
  Example: 
 ```
    console.log(this); // Points to the global object (e.g., window in a browser)
```
 ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/6718b7fb-78e7-4458-91cb-ee955c0b986f)

### 2.Function Context:
When this is used within a regular function (not an arrow function), its value is determined by how the function is called. If the function is called as a method of an object, this refers to that object.
  Example:
 ```
const person = {
  name: 'John',
  greet: function() {
    console.log(`Hello, my name is ${this.name}.`);
    console.log(this); // Points to the person object
  }
};

person.greet(); // Outputs: Hello, my name is John.

 ```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/498d09d9-38b2-4ac7-a2ff-a6c3c4c0a4e8)

### 3.Constructor Context:
When a function is used as a constructor (with the new keyword), this refers to the newly created object.

```
function MyClass() {
  this.property = 'value';
}
const myInstance = new MyClass();
console.log(myInstance); 

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/0bb4bf2e-96a8-4599-993c-d8e55520fdcf)

### 4.Event Handler Context:
In event handler functions, this often refers to the DOM element that triggered the event.

```
document.getElementById('myButton').addEventListener('click', function() {
  console.log(this); // Points to the clicked button element
});

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/86ca141e-3eb5-40be-9a3b-7c3cd99c451d)

### 5.Arrow Functions:
Arrow functions do not have their own this context. Instead, they inherit this from the enclosing scope.This behavior makes arrow functions particularly useful in certain situations, but it also means that you cannot directly manipulate the this value inside an arrow function using methods like bind, call, or apply as you would with regular functions.

If you need to manipulate the this object, you would typically use a regular function declaration or a function expression.

```
const arrowFunction = () => {
  console.log(this); // Inherits this from the surrounding context
};

arrowFunction();

```

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/f0e33b8f-22d6-4eb3-8d0a-be5a3eb9e5b1)


# JavaScript Promises

In JavaScript, a Promise is an object that represents the eventual completion or failure of an asynchronous operation and its resulting value. Promises provide a cleaner way to work with asynchronous code compared to traditional callback patterns, making it easier to handle complex sequences of asynchronous tasks.

```
<html>
<head>
    <title>JavaScript Promise with setTimeout() function example</title>
</head>
<body>
    <script>
        let passexam = true;

        let res = new Promise(function (resolve, reject) {
            setTimeout(() => {
                if (passexam) {
                    resolve("Dad gifted the new mobile.");
                } else {
                    reject("Dad has not gifted the mobile.");
                }
            }, 5 * 1000);
        });

        // Handle the resolved and rejected states of the Promise
        res.then((result) => {
            console.log(result); // This will be executed if the Promise is resolved
        }).catch((error) => {
            console.error(error); // This will be executed if the Promise is rejected
        });
    </script>
</body>
</html>

```
[Promise-setTimeOut.webm](https://github.com/NeverGiveUp143/JS/assets/112794374/49bb4499-ce72-4d70-a0f1-3da4a7aefa4c)

## 1.Chaining Promises:
One powerful feature of Promises is the ability to chain them together using the .then() method, allowing for more complex asynchronous workflows

```
const firstPromise = new Promise((resolve, reject) => {
  // Asynchronous operation
  resolve("First operation completed");
});

const secondPromise = (message) => {
  return new Promise((resolve, reject) => {
    // Asynchronous operation using the result of the first promise
    resolve(`${message}, second operation completed`);
  });
};

firstPromise
  .then((result) => {
    return secondPromise(result);
  })
  .then((finalResult) => {
    console.log(finalResult);
  })
  .catch((error) => {
    console.error("Error:", error);
  });

```

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/b72694c0-bc88-49e2-8845-5ec5f23a86f5)

### 2.Promise.all():
The Promise.all() method is used when you have multiple promises and you want to wait for all of them to complete

```
 const promise1 = Promise.resolve("Promise 1 resolved");
const promise2 = new Promise((resolve) => setTimeout(() => resolve("Promise 2 resolved"), 2000));

Promise.all([promise1, promise2])
  .then((results) => {
    console.log("All promises resolved:", results);
  })
  .catch((error) => {
    console.error("Error:", error);
  });

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/d9500c5e-b6fe-47c2-9002-d1bc9141fab7)

### 3.Promise.race() 
Promise.race() is a method that takes an array of promises and returns a new promise that is settled (either resolved or rejected) as soon as the first promise in the array is settled. It doesn't wait for all promises to be resolved or rejected; it resolves or rejects as soon as any of the promises in the array settles.

```
const promise1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Promise 1 resolved'), 2000);
});

const promise2 = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Promise 2 resolved'), 1000);
});

const promise3 = new Promise((resolve, reject) => {
  setTimeout(() => reject('Promise 3 rejected'), 1500);
});

const racePromise = Promise.race([promise1, promise2, promise3]);

racePromise
  .then((result) => {
    console.log('The first promise to settle:', result);
  })
  .catch((error) => {
    console.error('The first promise to be rejected:', error);
  });

```
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/4a0416b7-b815-4fbc-9d6b-ef30c09c924f)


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
 