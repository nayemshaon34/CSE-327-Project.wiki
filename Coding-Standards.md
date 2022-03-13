## Coding Standards: (Java Script)
## Naming Conventions:

## Variable Name:  
Always use the same naming convention for all of my code.  
### Examples:  
- Variable and function names written as __camelCase__  
- Global variables written in __UPPERCASE__  

## Spacing:  
- if/else/for/while this blocks should always use braces.
- We must use new line at the end of each file.
- Use spaces liberally throughout the code.

## Comments:  
- The initial letter of the comment should be capitalized and there should be a period at the conclusion.
- Between the comment token and the commet text, there must be a single space.

## Chained Method Call:  
<p>If a series of method calls is long to fit on a single line, the first call must be on a different line than 
the object being called. If the procedure has an impact on the xontext, an additional level of indentation is required</p>

## Semicolons:  
- Don't depend on automatic semicolon.

## Class Name:  
Class names should have a capital first letter __UpperCamelCase__.  
### Example:  
```
Class Hotel {
    static addRoom( room ){
         Hotel.rooms( room); }  
```
## Indentation and Line Breaks:  
<p>Tabs should be used for indentation.Even if the entire.Even if the entire file
is contained in a closure, the contents of that function should be indented by one tab:</p>  
### Example:  
```
(function Billing() {
           //Epressions indented
           
            function payBill() {
           //Expressions indented
           }
    }  
``` 





