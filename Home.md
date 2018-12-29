# Overview:

This component brings code generator functionalities to the ISCDE system. Some of the functionalities go from basic code generator utilities to services where other plug-ins can implement. One extension-points is created as well.

## Basic functionalities:

This component brings some base functionalities to generate code. Those functionalities can be used with the respective buttons on the provided view (**_Code View_**), namely the following ones:

* **Generate code** - Selected test like _sysout_ when the **_Generate code_** button is pressed, it will generate the corresponding code, in this case it will replace _sysout_ for _system.out.println("");_. Other cases are the _class name_ will generate a public constructor of the class with no parameters, _main_ will generate a main method like _public static void main(String[] args){}_.
Extensions made on the extension-point _snippet_ will be checked in this functionality that will be later explained;

* **Generate Getters and Setters** - Generate the setters and getters for the attributes in the class at the cursor position;

* **Comment/Uncomment block of code** - Comment or uncomment the selected block of code;

* **Generate toString()** - Creates the toString() method with the information of the class, with the name of the class and the respective fields and fields values;

* **Generate constructor with fields...** - Generates the constructor of the respective class with the attributes in the class;

* **Surround with try/catch** - Surrounds the selected text with a try/catch statement;

## Provided services:

This component provides some services that can be used together with other plug-ins. The provided services are the following:

* **_addSettersAndGetters(String path, List<String> fields)_** - Creates setters and getters for the fields received. The code will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class. The fields should be represented by the type of data and the name of the variable, with a space in between, e.g. "String name".


* **_addSettersAndGetters(String path, String field)_** - Creates a setter and getter for the field received.
The code will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class. The field should be represented by the type of data and the name of the variable, with a space in between, e.g. "String name".

* **_addFunction(String path, AccessibilityType acessability, String functionName, String returnType, List<String> parameters, boolean isStatic)_** - Creates a function on the determined path with more than one parameter. The function will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, it will be added at the end of the class, it will be added at the end of the class, it will be added at the end of the class, with a certain  accessibility, name, return type and static.

* **_addFunction(String path, AccessibilityType acessability, String functionName, String returnType, String parameter, boolean isStatic)_** - Creates a function on the determined path with only one parameter. The function will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, it will be added at the end of the class, it will be added at the end of the class, with a certain  accessibility, name, return type and static.

* **_addFunction(String path, AccessibilityType acessability, String functionName, String returnType, String parameter, boolean isStatic)_** - Creates a function on the determined path with no parameters. The function will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, it will be added at the end of the class, with a certain  accessibility, name, return type and static.

* **_addMethod(String path, AccessibilityType acessability, String methodName, List<String> parameters, boolean isStatic)_** - Creates a method on the determined path with more than one parameter. The method will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, with a certain  accessibility, name and static.

* **_addMethod(String path, AccessibilityType acessability, String methodName, String parameter, boolean isStatic)_** - Creates a method on the determined path with only one parameter. The method will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, with a certain  accessibility, name and static.

* **_addMethod(String path, AccessibilityType acessability, String methodName, boolean isStatic)_** - Creates a method on the determined path with no parameters. The method will be added after the last function/method found in the path class, if the are no other functions/methods in the class, it will be added at the end of the class, with a certain  accessibility, name and static.

* **_addField(String path, AccessibilityType acessability, String fieldName, String fieldType, boolean isStatic)_** - Creates a field on the determined path. The field will be added after the last field found in the path class, if the are no other fields in the class, it will be added at the end of the class, with a certain accessibility, type, name and static.

* **_addClass(String path, AccessibilityType acessability, String className)_** - Creates a new java class with a certain accessibility and name on the determined path.


NOTE: AccessibilityType is a ENUM that has the following options: _PRIVATE_, _PROTECTED_ and _PUBLIC_. The contributor should use this ENUM to define the type of accessibility the respective code statement will have.
 

## Extension-points:

There is one available extension-points: _**snippets**_. This brings the opportunity to contributors create their own snippets by using the following extension: 

 `<extension`
         `id="snippet"`
         `name="Snippet"`
         `point="pt.iscte.pidesco.codegenerator.snippets">`
      `<snippet`
            `class="YOURCLASSPATH">`
      `</snippet>`
   `</extension>`

To use this extension, the contributor must implement the interface **_UserCode_**. This comes with the need to implement the function _**addUserCode()**_, that returns a list of **_UserCodeGenerator_**.

_**UserCodeGenerator**_ is a class with the following constructor:
 
`public UserCodeGenerator(HashMap<String, String> macroToCode, RangeScope rangeScope) {`
	...
`}`

This constructor will define the code that will be originated from the macro and in which range scope it will work on.

* first attribute is a an _HashMap<String, String>_ with the **key** being the **macro** and the **value** being the **code**.

* second attribute is an ENUM _RangeScope_. This ENUM will define the range scope where the macro will work inside the code, having the following options:
  * _ALL_ (Works everywhere in the code);
  * _INSIDECLASS_ (Only works inside a class brackets);
  * _OUTOFCLASS_ (Only works outside a class brackets);
  * _INSIDEMETHOD_ (Only works inside a method);
  * _OUTSIDEMETHOD_ (Only works outside a method);

After the contributor implementation, the new snippets will be added at the start of the system.
To have access to the respective macros, the user only needs to select the text and click on the **"Generate code"** button, and if the macro exists on the system and passes throw the range scope condition, it will be replaced by the respective code.

Example of the snippet extension point:

`package pt.iscte.pidesco.codegenerator.ext;`

`import java.util.ArrayList;`
`import java.util.HashMap;`
`import java.util.List;`

`import pt.iscte.pidesco.codegenerator.extensibility.RangeScope;`
`import pt.iscte.pidesco.codegenerator.extensibility.UserCode;`
`import pt.iscte.pidesco.codegenerator.extensibility.UserCodeGenerator;`

`public class UserSnippet implements UserCode{`
	
	`@Override`
	`public List<UserCodeGenerator> addUserCode() {`
		`ArrayList<UserCodeGenerator> list = new ArrayList<UserCodeGenerator>();`
		
		`HashMap<String,String> hm1 = new HashMap<String,String>(); `
		`hm1.put("comment1", "/*Comment template\n*/");`
		`UserCodeGenerator usg1 = new UserCodeGenerator(hm1, RangeScope.ALL);`
		
		`HashMap<String,String> hm2 = new HashMap<String,String>();`
		`hm2.put("iterator", "iterator++");`
		`UserCodeGenerator usg2 = new UserCodeGenerator(hm2, RangeScope.INSIDEMETHOD);`
		
		`HashMap<String,String> hm3 = new HashMap<String,String>();`
		`hm3.put("log_method", "public void log_method(){\n\t\tSystem.out.println(\"log.test\");\n\t}");`
		`UserCodeGenerator usg3 = new UserCodeGenerator(hm3, RangeScope.OUTSIDEMETHOD);`
		
		`HashMap<String,String> hm4 = new HashMap<String,String>();`
		`hm4.put("comment2", "/*Comment method\n\n*/");`
		`UserCodeGenerator usg4 = new UserCodeGenerator(hm4, RangeScope.INSIDECLASS);`
		
		`HashMap<String,String> hm5 = new HashMap<String,String>();`
		`hm5.put("import", "import java.io.File;\nimport java.io.FileReader;\nimport java.io.IOException;\n");			`
		`UserCodeGenerator usg5 = new UserCodeGenerator(hm5, RangeScope.OUTOFCLASS);`
		`list.add(usg1);`
		`list.add(usg2);`
		`list.add(usg3);`
		`list.add(usg4);`
		`list.add(usg5);`
		`return list;`
	`}`
`}`
