# JS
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
     const button = document.getElementById('button1');

     button.addEventListener('click', function() {
           console.log('Button clicked!');
     });

## 3.Event Object:
When an event occurs, an event object is automatically created and passed to the event handler. This object contains information about the event, such as the type of event, the target element, and any additional data.

   Example: Accessing the event object in a click event handler
        const button = document.getElementById('button2');

        button.addEventListener('click', function(event) {
           console.log('Button clicked!');
           console.log('Event type:', event.type);
           console.log('Target element:', event.target);
        });

## Event Propagation:
Events in the DOM tree can propagate in two phases: capturing phase and bubbling phase. You can control this flow using the addEventListener method's third parameter (useCapture). By default, it's set to false, which means events follow the bubbling phase.

  ### 1.Event Bubbling:
   In the bubbling phase, an event starts from the target element that triggered the event and bubbles up the DOM hierarchy.
   The event first triggers on the target element, then on its parent, and so on, until it reaches the root of the document.
   Bubbling is the default behavior for most events in the DOM.

  Example: Bubbling phase

      const parentElement = document.getElementById('parentElement');

      parentElement.addEventListener('click', function() {
         console.log('Parent element clicked!');
      });

      const childElement = document.getElementById('childElement');

      childElement.addEventListener('click', function() {
          console.log('Child element clicked!');
      });
    
    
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

