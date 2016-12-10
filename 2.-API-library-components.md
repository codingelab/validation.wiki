# Codingelab validation components 
###The API library has 11 types of components which are:
 01. Letters component, accepts any letters exist in the ASCII code.
 02. Letters in range component, accepts letters only from a given range.
 03. Letters out of range component, accepts letters only out of a given range.
 04. Numbers component, accept any number from 0 to 9.
 05. Numbers in range component, accepts any number from a given range.
 06. Numbers out of range component, accepts any number out of a given range.
 07. Special characters component, accepts any special characters.
 08. Special characters in range component, accepts any special characters
     from a given range.
 09. Special characters out of range component, accepts any special characters
     out of a given range.
 10. White spaces component, accepts any white spaces (space, tab, entry, vertical spaces).
 11. Spaces component, accepts only spaces (does not accepts tab, entry and vertical spaces).




##The following samples demonstrate the 11 components and when an input is considered to be valid or invalid.   

**letters component, with valid input**, as mentioned earlier in "API library configuration" page.
```java
StringValidation validation=Validator.decorate(Regex.letters());
// valid input
validation.setInput("helloworld");
if(!validation.isValid()){
   System.out.println(validation.getError());
}
```
**Letters component, with invalid input.**
```java
StringValidation validation=Validator.decorate(Regex.letters());
validation.setInput("hello world_1");
if(!validation.isValid()){
   System.out.println(validation.getError());
}
```
**Output:**
```java
input cannot contain numbers
input cannot contain white spaces
input cannot contain special characters
```
<hr>