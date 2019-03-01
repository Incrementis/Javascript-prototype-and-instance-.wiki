# Welcome to the Javascript-prototype-and-instance- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-stack-trace-with-caller-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-operator-in-/wiki)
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

The following explanation should also work for passed method(s) to instances.

_**Table Structure Explanation:**_

* The first column describes the identification number of an example.

* The second column describes an example code.

* The third column describes with the help of images how the code behaves within the [_**debugger tool`s**_](https://developers.google.com/web/tools/chrome-devtools/?utm_source=dcc&utm_medium=redirect&utm_campaign=2018Q2) console (Press F12 in [chrome](https://www.google.com/chrome/) to open it).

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
* ❗️ The first version uses the keyword [_**this**_](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki) within _**myClass**_ to allow an inheritable property "_name_".
* Two instances are created (_**ChildOne**_ and _**ChildTwo**_).
* In the column "_Console_" the blue letter **A** represents _**ChildOne**_, **B** represents _**ChildTwo**_ and **C** represents the function _**myClass**_.
* The two instances inherit the property "_name_" from _**myClass**_. That is why _**ChildOne**_ has the string value "_Gandalf_".
* ChildTwo has the string value "_Bilbo_", because its property "_name_" is changed afterwards.
* ❗️ **C** shows that _**myClass**_ has no defined "_name_" property within "_prototype:{constructor: f}_". This should mean that there is no parent property which could be accessed.
 

_**02 - Description:**_ 
* ❗️ The second version uses the keyword _**prototype**_ outside _**myClass**_ to allow an inheritable property "_name_".
* Two instances are created (_**ChildOne**_ and _**ChildTwo**_).
* In the column "_Console_" the blue letter **A** represents _**ChildOne**_, **B** represents _**ChildTwo**_ and **C** represents the function _**myClass**_.
* ❗️ In this case _**ChildOne**_ has no independent property "_name_", but instead it uses the property "_name_" of _**myClass**_. This can be seen in **C** under "_prototype: {name:"Arwen", constructor: f}_". By outputing _**ChildOne.name**_ the value should be _**Arwen**_.
* ❗️ _**ChildTwo**_ has an own property "_name_" with the string value "_Bilbo_" and should have access to the property "_name_" of _**myClass**_. If e.g. direct property "_name_" should be deleted then _**ChildTwo**_ property "_name_" would have the value "_Arwen_".


:closed_book: It seems that an instance would always look for properties and methods first in its own context. And if it doesn´t find it there, it would search for it in its prototype until it reaches the global Object.
If it doesn´t find it there either then the property should be _**undefined**_.


## Content

The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-prototype-and-instance-/blob/master/wiki_images/Figure1.png)

* The checkboxes "_Name, Haircolor and Size_" should be needed to define what kind of attribute the child should have.

* 🅱️ utton "_MAKE_" should create an instance Child which randomly generated attributes should be seen beneath the header "_Explanation_".

* After making a "_Child_", the checkbox "_Walk_" and the button "_Talk(tell real name)_" should be visible. 

* "_Walk_" should be a "_Child_" only attribute and should have no connection to its "_Parents_".

* 🅱️ utton "_Talk(tell real name)_" should show the context attribute _**Name**_ of the "_Child_". The name shown in area "_Explanation_" should be the "_Parents_" name.

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.
