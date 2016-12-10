To use this API library correctly, programmers need follow these two steps:
  1. Add the API library to your project (add the API to your build path).
  2. Write these four lines in your code.
`````````java
/*
 * Step 1:
 * To create an object of StringValidation use a class which is called Validator.
 * The Validator.class has many methods to instantiate an object of type StringValidation. 
 * However, for now let us use the decorate(regexs:Regex):StringValidation method.
 * The argument of the decorate method accept an objects of type Regex which will 
 * be covered later on in the components section of this documentation.
 */
StringValidation validation=Validator.decorate(regex:Regex);
/*
 * Step 2:
 * After creating an object of type StringValidation, pass the input that 
 * need to be validated using the following method setInput(input:String)
 */
validation.setInput(input:String);
/*
 * Step 3:
 * Check whether the input which has been given in the step 2 is valid or not
 * by using validation.isValid():boolean method 
 */
if(!validation.isValid()){
  /*
   * Step 4:
   * Do whatever you like. e.g. print the errors
   */
   System.out.println(validation.getError());
}
````````` 
Sample 1: How to validates letters.
```java
StringValidation validation=Validator.decorate(Regex.letters());
// valid input
validation.setInput("helloworld");
// since the input is valid, there is not error at all
if(!validation.isValid()){
   System.out.println(validation.getError());
}
```
Sample 2: How to validate letters.
```java
StringValidation validation=Validator.decorate(Regex.letters());
// valid input
validation.setInput("hello world_1");
// since the input is invalid
if(!validation.isValid()){
   // print the errors
   System.out.println(validation.getError());
}
```
the Output of sample 2:
```java
input cannot contain numbers
input cannot contain white spaces
input cannot contain special characters
```
