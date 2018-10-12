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

//Now a property for "myClass" is defined 
//Name of property does not have to be "Property"
myClass.prototype.Property = "House";

//Now a method for "myClass" is defined
//Name of method does not have to be "Method"
myClass.prototype.Method = function()
{
	return "Blueprint for House";
}

//An instance of "myClass"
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

//Now a property for "myClass" is defined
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

In the following table, there should be shown two ways of passing propertie(s) to an instance.

The following explanation should also work for passing method(s) to instances.

_**Table Structure Explanation:**_

* The first column describes the identification number of an example.

* The second column describes an example code.

* The third column describes with the help of images how the code behaves within the [_**debugger tool`s**_](https://developers.google.com/web/tools/chrome-devtools/?utm_source=dcc&utm_medium=redirect&utm_campaign=2018Q2) console.

* A row is a version how to pass propertie(s) to instances

<table>
         <tr>
                <th>Nr</th>
                <th>Code</th>
                <th>Console</th>
        </tr>
        <tr>
                <td><b>01</b></td>
                <td><pre lang="javascript">
function myClass()
{
    this.name = "Gandalf";
}
<br>
//myClass.prototype.name = "Arwen"
<br>
var ChildOne = new myClass();
var ChildTwo = new myClass();
<br>
ChildTwo.name = "Bilbo";
<br>
console.log(ChildOne);
console.log(ChildTwo);
console.dir(myClass);
                    </pre>  
                <td>
<img src="https://github.com/Incrementis/Javascript-prototype-and-instance-/blob/master/wiki_images/Figure2.png">
<br>
<img src="https://github.com/Incrementis/Javascript-prototype-and-instance-/blob/master/wiki_images/Figure3.png">
                </td>
        </tr><tr>
                <td><b>02</b></td>
                <td><pre lang="javascript">
function myClass()
{
    //this.name = "Gandalf";
}
<br>
myClass.prototype.name = "Arwen"
<br>
var ChildOne = new myClass();
var ChildTwo = new myClass();
<br>
ChildTwo.name = "Bilbo";
<br>
console.log(ChildOne);
console.log(ChildTwo);
console.dir(myClass);
                    </pre>  
                <td>
<img src="https://github.com/Incrementis/Javascript-prototype-and-instance-/blob/master/wiki_images/Figure4.png">
<br>
<img src="https://github.com/Incrementis/Javascript-prototype-and-instance-/blob/master/wiki_images/Figure5.png">
                </td>
        </tr>
</table>

_**01 - Description:**_ 
🥇TODO

_**02 - Description:**_ 
🥇TODO


## Relations

|Nr|Code|Console|Grafic|
|:-|----|-------|-----:|
|01|----|-------|------|
|02|----|-------|------|
|03|----|-------|------|
|--|----|-------|------|


## Content

STILL IN WORK!
