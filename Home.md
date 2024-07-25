# JS

# JS Engine

A JavaScript engine is a software component that executes JavaScript code. It translates human-readable JavaScript code into machine-readable instructions that the computer's hardware can execute.

**Notable JavaScript Engines**

![image](https://github.com/user-attachments/assets/44afa4fa-f3ca-4cc5-a9c2-f5c1e518f2fd)

![image](https://github.com/user-attachments/assets/0cf07f49-5d75-412b-a11c-01c203a0a8bf)


1. Javascript source code is passed to "Parser"

2. Parser divides the code into multiple tokens

3. It is converted into AST (Abstract Syntax Tree), a tree-like structure that represents functions, conditionals, scopes etc.

4. This AST is passed to the interpreter which converts the code into Bytecode.

5. At the same time engine is actually running the Javascript code

6. Bytecode is used by optimizing compiler along with [profiling data](https://github.com/NeverGiveUp143/JS/wiki/Extra-Info#what-profiling-data-includes)

7. "Optimizing compiler" make certain assumptions based on profiling data and produces highly optimized machine code.

Sometimes there is a case where the 'optimization' assumption is incorrect and then it goes back to the previous version via the "Deoptimize" phase (where it actually becomes the overhead to us)

JS Engine usually optimizes "hot functions" and uses inline caching techniques to optimize the code.


## Execution Flow of V8

![image](https://github.com/user-attachments/assets/cfcfb8b3-0409-46de-b8f0-7f520ceaf171)

**The execution flow in the V8 JavaScript engine can be summarized as follows:**

### Parsing and Compilation

**Parsing**

* The V8 engine first parses the JavaScript code into an Abstract Syntax Tree ([AST](https://github.com/NeverGiveUp143/JS/wiki/Extra-Info/_edit#what-is-ast-abstract-syntax-tree)).
* The parser breaks down the code into tokens and constructs the AST, which represents the hierarchical structure of the code.

**Compilation**

* V8 uses a Just-In-Time (JIT) compilation approach to convert the AST into optimized machine code.
* Initially, the Ignition interpreter compiles the AST into bytecode, which is a lower-level representation of the JavaScript code.
* The TurboFan compiler then analyzes the bytecode and generates highly optimized machine code that can be efficiently executed.

### Execution

**Call Stack and Heap**

* V8 maintains a call stack to keep track of the functions being called and their execution contexts.
* The heap is where objects and other data structures are stored in memory.

**Event Loop**

* Since V8 lacks its own event loop, it integrates with the event loop provided by the hosting environment (e.g., the browser's event loop or the libuv library in Node.js).
* The event loop handles asynchronous tasks, such as I/O operations, by offloading them to separate threads or the operating system, ensuring the main JavaScript thread remains responsive.

### Inline Caching

* V8 uses Inline Caching (IC) to optimize property access and method calls.
* ICs keep track of the shapes of objects and the locations of their properties, allowing for faster lookups during execution.

### Garbage Collection

* V8 employs a generational garbage collector to automatically manage the memory used by the JavaScript application.
* The garbage collector periodically identifies and reclaims memory occupied by objects that are no longer in use.

By leveraging these techniques, the V8 JavaScript engine is able to provide high-performance execution of JavaScript code, enabling the development of complex and responsive web applications and server-side JavaScript environments like Node.js.

## JavaScript Runtime

A JavaScript runtime environment is a software framework that allows JavaScript code to be executed outside of a web browser. The most popular JavaScript runtime environments is:

**Node.js**

Node.js is a free, open-source, cross-platform JavaScript runtime environment that enables developers to run JavaScript on the server-side. It was created in 2009 and allows developers to create servers, web apps, command line tools and scripts using JavaScript.
Node.js is built on top of the V8 JavaScript engine, which is the same engine used by the Google Chrome browser to execute JavaScript. This allows Node.js to provide a server-side runtime for executing JavaScript code

## Interpreter , Compiler and JIT

An interpreter, compiler, and JIT (Just-In-Time) compiler are different approaches for executing code written in a high-level programming language:

### Interpreter

An interpreter directly executes the source code or bytecode line by line without compiling it to machine code first. It translates each statement into machine instructions and immediately executes them. Interpreted languages include Python, Ruby, and JavaScript (in web browsers).

### Compiler

A compiler reads the entire source code, analyzes it, and translates it into machine code or executable program all at once before execution. The generated machine code can then be executed directly by the computer's processor. Compiled languages include C, C++, and Rust.

### JIT Compiler

A JIT compiler is a combination of an interpreter and a compiler. It first interprets the bytecode, but when it identifies frequently executed code segments (hot spots), it compiles those segments into machine code at runtime. This allows the JVM to optimize the code based on runtime information. The compiled code is then cached for subsequent executions.
JIT compilers are used in Java and .NET runtimes. They provide the flexibility of interpretation with the performance benefits of compilation for frequently executed code.

### In summary:
**Interpreter:** Executes code line by line without compiling
**Compiler:** Translates entire source code to machine code before execution
**JIT Compiler:** Interprets bytecode initially, compiling frequently executed parts to optimized machine code at runtime

The call stack and memory heap are two fundamental concepts in computer programming that manage how data is stored and accessed during the execution of a program. Understanding these concepts is crucial for optimizing performance and debugging issues such as memory leaks and stack overflows.

**Call Stack**

The call stack is a stack data structure that keeps track of active subroutines (or function calls) in a program. It follows the Last-In, First-Out (LIFO) principle, meaning the last function called is the first one to complete execution and return control to the previous function.

**How It Works**

When a function is called, a new stack frame is created and pushed onto the call stack. This stack frame contains:

**Return Address:** The location in the code to return to after the function finishes executing.

**Local Variables:** Variables defined within the function.

**Parameters:** Arguments passed to the function.

When the function completes, its stack frame is popped off the stack, and control returns to the function that called it.
Example
Consider the following JavaScript code:

````

function greet() {
    console.log("Hello");
}

function main() {
    greet();
}

main();

````

1. When main() is called, a stack frame for main is created and pushed onto the call stack.
2. Inside main(), greet() is called, so a new stack frame for greet is pushed on top of the stack.
3. The greet function executes and prints "Hello", then its stack frame is popped off, returning control to main.
4. Finally, main completes, and its stack frame is also popped off.

The call stack during execution would look like this:
````
| greet() |
| main()  |
````

**Stack Overflow**

A stack overflow occurs when there are too many nested function calls, exhausting the stack's allocated memory. This is often due to excessive recursion without a base case. For example:

````
function recursive() {
    recursive(); // Calls itself indefinitely
}

recursive();

````
This will eventually lead to a stack overflow error.

### Memory Heap

**Definition**

The memory heap is a region of a computer's memory used for dynamic memory allocation. Unlike the call stack, the heap does not follow a strict LIFO order and allows for the allocation and deallocation of memory at any time.

**How It Works**

When a program needs to allocate memory for objects or data structures that may change in size or need to persist beyond the current function call, it uses the heap. Memory on the heap is managed through pointers and references, allowing for more flexible memory usage.
Example
In JavaScript, objects and arrays are stored in the heap:

````
let obj = { name: "Alice" }; // Allocated in the heap
let arr = [1, 2, 3]; // Allocated in the heap

````
In this case, obj and arr are stored in the heap, and their references are stored in the call stack. When a function that uses these variables completes, the references in the call stack are removed, but the objects in the heap remain until they are no longer referenced and can be garbage collected.

### Memory Management

Memory management in the heap can lead to issues such as memory leaks if allocated memory is not properly released. Languages like JavaScript manage memory automatically through garbage collection, which periodically frees up memory that is no longer in use.

### Summary

**Call Stack:** A LIFO structure that manages function calls, storing return addresses, local variables, and parameters. It is prone to overflow with excessive recursion.

**Memory Heap:** A dynamic memory area that allows for flexible allocation and deallocation of memory for objects and data structures. It requires careful management to avoid memory leaks.

Understanding these two memory management concepts is crucial for efficient programming and debugging in languages that utilize them, such as JavaScript, C, and others.

## Memory leak

A memory leak occurs when a program allocates memory on the heap but fails to release it after it is no longer needed. This can lead to increased memory usage over time, potentially exhausting available memory and causing the application or system to slow down or crash.
Causes of Memory Leaks

**Failure to Free Memory:** When dynamically allocated memory is not freed.

**Lost References:** When pointers to allocated memory are overwritten or go out of scope, making it impossible to free the memory.

**Circular References:** In languages with garbage collection, circular references can prevent memory from being freed.Here are some common causes of memory leaks in JavaScript with examples:

1. **Failing to Clear Event Listeners**
Event listeners attached to DOM elements can lead to memory leaks if they are not properly removed when the associated DOM elements are removed or no longer needed.

````
// Attach event listener
document.getElementById('myButton').addEventListener('click', onClick);

function onClick() {
  // Handle click event
}

// Remove button from DOM
document.getElementById('myButton').remove();
````
In this example, even though the button has been removed from the DOM, the onClick function is still referenced by the event listener, preventing it from being garbage collected. To fix this, you should remove the event listener when the button is removed:

````
// Attach event listener
const button = document.getElementById('myButton');
button.addEventListener('click', onClick);

function onClick() {
  // Handle click event
}

// Remove button from DOM and clear event listener
button.removeEventListener('click', onClick);
button.remove();

````
**2. Keeping References to Objects Unnecessarily**
Holding onto references to objects that are no longer needed can prevent them from being garbage collected, leading to memory leaks.

````
let cache = [];

function addToCache(obj) {
  cache.push(obj);
}

function useCache() {
  for (let i = 0; i < cache.length; i++) {
    // Use cached object
  }
}

````
In this case, if addToCache is called repeatedly without removing items from the cache array, the memory used by the cached objects will not be freed, causing a memory leak. To prevent this, you should remove references to objects when they are no longer needed:

````
let cache = [];

function addToCache(obj) {
  cache.push(obj);
}

function useCache() {
  for (let i = 0; i < cache.length; i++) {
    // Use cached object
  }
  cache = []; // Clear cache
}
````

**3. Circular References**
Circular references occur when two or more objects hold references to each other, preventing the garbage collector from collecting them. This can happen when using closures or certain data structures.

````
function createCircularReference() {
  let obj1 = {};
  let obj2 = {
    ref: obj1
  };
  obj1.ref = obj2;
  return obj1;
}

let circularRef = createCircularReference();

````
In this example, obj1 and obj2 have circular references, preventing them from being garbage collected. To avoid this, you should break the circular reference by setting one of the references to null:

````
function createCircularReference() {
  let obj1 = {};
  let obj2 = {
    ref: obj1
  };
  obj1.ref = obj2;
  return obj1;
}

let circularRef = createCircularReference();
circularRef.ref.ref = null; // Break circular reference

````

To avoid memory leaks in JavaScript, it's important to:
1. Remove event listeners when associated DOM elements are removed or no longer needed.
2. Remove references to objects when they are no longer needed.
3. Break circular references by carefully managing object references.

Additionally, tools like the Chrome DevTools Memory panel can help identify and diagnose memory leaks in JavaScript applications.

## Garbage collection
 Garbage collection in JavaScript is the process of automatically freeing up memory occupied by objects that are no longer in use by the program. The JavaScript engine's garbage collector periodically identifies and removes these unused objects to prevent memory leaks and optimize memory usage.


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


