# DOM (Document Object Model)

## DOM Methods

 ### getElementById
     Returns a reference to the element with the specified id. 
   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/c78fc291-f677-4a64-b1a9-92b3b8275443)

 ### getElementsByTagName
     Returns a collection of elements with the specified tag name.
   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/dcbe965f-7e34-43bd-a143-f75cd428ffe7)
 
 ### getElementsByClassName
    Returns a collection of elements with the given class name.
   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/66bbe40c-5fbc-4e25-aeba-d3c961903946)

 ### querySelector and querySelectorAll
    The 'querySelector' method is used to select the first element that matches a specified CSS selector within the document. It returns the first matching element or null if no matches are found.

    The 'querySelectorAll' method is used to select all elements that match a specified CSS selector within the document. It returns a NodeList containing all matching elements or an empty NodeList if no matches are found.
   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/46bd8008-f9d1-4a25-b204-3d7c43fea8a8)

### createElement and appendChild
    The 'createElement' Creates a new HTML element with the specified tag name. 
 
    The 'appendChild' Appends a node as the last child of a parent node.
   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/cee955db-ba9e-4940-9996-ed351cc20f50)

### removeChild
    Removes a child node from its parent.

 ```
<!DOCTYPE html>
<html>
  <head>
    <title>Hello, World!</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
      <div id = 'parentElement'>
        <ul>
          <li>Item 1</li>
          <li>Item 2</li>
        </ul>
      </div>
  </body>
  <script>
  
  const parentElement = document.getElementsByTagName('div')
  
  const childElementToRemove  = document.getElementsByTagName('ul')
  
  console.log(parentElement)
  
  console.log(childElementToRemove)
  
  parentElement[0].removeChild(childElementToRemove[0])
  
  console.log(parentElement)
  
  </script>
</html>

```

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/a563d87a-b1ae-4e47-a56e-681cabb1aeb1)

### insertBefore
 The insertBefore method is used to insert a node (an existing node) before a reference node as a child of a specified parent node. It is a method of the parent node in the Document Object Model (DOM). The syntax is as follows:

```
 parentNode.insertBefore(newNode, referenceNode);

```
* 'parentNode': The node to which you want to append the new node.
* 'newNode': The node to be inserted.
* 'referenceNode': The node before which the new node will be inserted.
   
![image](https://github.com/NeverGiveUp143/JS/assets/112794374/27536cd2-d210-4a04-be20-e36e9c00fe1a)


## DOM Properties
 
  ### innerText :
      
  ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/6e56cb7a-28d8-4c00-9b9f-09ba954a6773)


  ### innerHTML :

   ![image](https://github.com/NeverGiveUp143/JS/assets/112794374/8a52e3fa-61f2-46ac-87de-e5a217f5ee5d)


  ### Key Differences:

  1. HTML Tags:
          *  innerText treats content as plain text and does not parse or render HTML tags.
          *  innerHTML parses and renders HTML tags, allowing for the inclusion of HTML elements.

   2. Performance:
          * In general, innerText is faster than innerHTML because it doesn't involve parsing and rendering HTML.


## DOM Nodes

* The entire document is a document node
* Every HTML element is an element node
* The text inside HTML elements are text nodes
* Every HTML attribute is an attribute node (deprecated)
* All comments are comment nodes

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/6a02ca45-987c-4e6b-ab35-f3713e2b6f59)

With the HTML DOM, all nodes in the node tree can be accessed by JavaScript.

New nodes can be created, and all nodes can be modified or deleted.

### Node Relationships

The nodes in the node tree have a hierarchical relationship to each other.

The terms parent, child, and sibling are used to describe the relationships.

* In a node tree, the top node is called the root (or root node)
* Every node has exactly one parent, except the root (which has no parent)
* A node can have a number of children
* Siblings (brothers or sisters) are nodes with the same parent

![image](https://github.com/NeverGiveUp143/JS/assets/112794374/c372feb1-77a3-43ea-b88d-571857cda305)



 
