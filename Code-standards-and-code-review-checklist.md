This page list every controversial topic that have been discussed during technical discussions, as well as the team consensus for each. Please add any new one as you see fit (with team approval of course). Any rule that is already covered by eslint or grunt checkAll is not defined here.

# Programming conventions
## Generic rules
### Variable names
Variable name should be meaningful, and shouldn't be shortened. New code should use const and let.
```javascript
const screenList = []; // good
const sl = []; // bad
var screenList = [];// also bad
var scrnLst = []; // what is wrong with you
```
### Class definition
Class definition is up to the developer and is not enforced. It is fine to use the `class` keyword, or to make an object literal, or a function and define the prototype methods afterward. 

Since `Fixed Layout Phase 2`, we now have the `transform-class-property` babel plugin. We can now use it for **static properties** and **bound methods** without using .bind manually. However, we should not use it for normal properties which should still be used in the constructor.
```javascript
class Car {
  static carbonCost = 0; // static property defined before constructor
  static destroyAllCars(){} // static method defined before constructor

  constructor(){
    this.wheelNumber = 4; // normal property defined in constructor
  }
  
  fuelEmptyHandler = () => {} // No need for .bind thanks to arrow function
}
```

### Event handlers
 Every event handler (i.e function that are called when a certain event is triggered) should be named eventNameHandler (examples: `clickHandler`, `featureChangeHandler`)

### Array Methods
Instead of forEach, Array.cmcEach should be used. 

### Dom Methods
Access to the DOM should be done through the DomUtils class.
In particular, make sure to use `DomUtils.getCmcClientBoundingRect(element)` instead of the native equivalent, as the native version doesn't work well on IE11.

## React
### Dom element class name in code

In a jsx template, it is okay to specify the className as a string directly in the attribute if the class is only used once. Otherwise, it needs to be taken out as a constants. If the class is used by multiple components, it should be shared by importing / injecting it in every component from one place.

### function definition in Render
When inside the `render` method of a react component, you shouldn't define any new function. That means you should not create arrow function like so
```javascript
// BAD
<div onClick={()=>{console.log('hello'}}></div>
```
or use bind
```javascript
// BAD
<div onClick={this.myMethod.bind('hello')></div>
```
or declare function using the function keyword.

Instead, you should prepare your handler directly in the constructor / component will mount, and assign it directly like so
```javascript
// GOOD
<div onClick={this.myMethodHello}></div>
```

### Higher Order Component
Higher order components are decorated component. This is useful when sharing behaviour between multiple components. (good video on the topic https://www.youtube.com/watch?v=LTunyI2Oyzw&t=134s). 

It is important to decorate the component when it is defined, **not in the render function where it is used**. This is because if done in the render function, React will not be able to recognise it at the next render and will instanciate a new component, making unnecessary renders.
> MyComponent.js
```javascript
//good
class MyComponent extends CmcComponent{
}
return myCrazyDecorator(MyComponent);
```

> MyOtherComponent.js
```javascript
//bad
render(){
   const Component = myCrazyDecorator(MyComponent)
   return <div><Component/></div>
}
```

## JSDOCS

jsdocs allows for IDE users to have proper autocompletion in JavaScript. However, as they are merely a comment addition, they require rigour, and as such, a lot of them are either wrong, incomplete or downright missing in the codebase. 

**Future code reviews need to check that:**
- Any new **public facing** function, method or class has an associated jsdoc.
- Any jsdoc specifies:
    - The parameters (type and name)
    - The return (type and name) (if the function returns something)
    - properties (type and name) for classes.
While it is not mandatory to add jsdoc to existing code that is missing it when you touch said code, it is encouraged.
- Functions that receives object as parameters can use either typedef or inline object definition. While both are acceptable, think about what suits best your case, depending on the number of property, reuse of that object etc. Examples:

```javascript
// Using typedef
/**
* @typedef {Object} HeaderColour
* @property {string} value
**/

/**
* @param {HeaderColour} headerColour
**/

```
```javascript
// Using inline object definition
/*
* @param {Object} headerColour
* @param {String} headerColour.value
*/
```


