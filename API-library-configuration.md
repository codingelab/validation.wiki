To use this API library correctly, programmers need follow these two steps:
  1. Add the API library to your project (add the API to your build path).
  2. Write these four lines in your code.
`````````java
/*
 * step 1:
 * To create an object of StringValidation use a class which is called Validator
 * Validator.class has many methods to instantiate an object of type StringValidation. 
 * However, for now use the decorate(regexs:Regex):StringValidation method.
 * The argument of the decorate method accept an array of type Regex which will be covered 
 * in the components section of this tutorial.
 */
StringValidation validation=Validator.decorate(regex:Regex);
/*
 * step 2:
 * After creating an object of type StringValidation, pass the input that need to be validated 
 * using the following method setInput(input:String)
 */
validation.setInput(input:String);
/*
 * step 3:
 */
if(!validation.isValid()){
  /*
   * step 4:
   * do whatever you like. e.g. print the errors
   */
   System.out.println(validation.getError());
}
````````` 
