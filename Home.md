# Welcome to the Javascript-prototype-and-instance- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-stack-trace-with-caller-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

Javascript gives the option to inherit [properties and methods](https://en.wikipedia.org/wiki/Property_(programming)) by prototype.
A simple example follows:
```javascript
//Serves as "class" like known e.g. in C++ or Java
function myClass()
{}

//Now a property for "myParent" is defined 
//Name of property does not have to be "Property"
myClass.prototype.Property = "House";

//Now a method for "myParent" is defined
//Name of method does not have to be "Method"
myClass.prototype.Method = function()
{
	return "Blueprint for House";
}

//An instance of "myParent"
var Child = new myClass();


//Outputs string value "House"
console.log(Child.Property);

//Outputs string value "Blueprint for House"
console.log(Child.Method());
```
In the listing above an instance of _**myParent**_ is done with the keyword [**_new_**](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/new).

Every instance has its own properties and methods.
A change from one instance should not influence the properties and methods from another instance.
For clarification an example follows:

```javascript
//Serves as "class" like in C++ or Java
function myClass()
{}

//Now a property for "myParent" is defined
myClass.prototype.Property = "House";


//Two Instances
var ChildOne = new myClass();
var ChildTwo = new myClass();

//Changing Property of "ChildOne"
ChildOne.Property = 42;

//Outputs 42
console.log(ChildOne.Property);

//Outputs the string value "House", 
//because the change is only done within instance "ChildOne"
console.log(ChildTwo.Property);
```

🥇 TODO: Difference beetween this.Property - if needed!!

## Relations

|Nr|Code|Console|Grafic|
|:-|----|-------|-----:|
|--|----|-------|------|
|--|----|-------|------|
|--|----|-------|------|
|--|----|-------|------|


## Content

STILL IN WORK!
