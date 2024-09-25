### Presentation

It is a feature in JavaScript, introduced in ES6.

### Syntax :

`const functionName = (parameters) => {`
    `// function body`
`};`

### Key features :
- Short function : const add = (a, b) => a + b; 
- Useful in situations like Callbacks (maintain teh context of this) : Arrow function doesn't have its own this context, it rather inherets this from the surrounding scope
- Implicit Return : In case of single expression, we can omit the return keyword

### Difference between Regular function and Arrow function :
![image](https://github.com/user-attachments/assets/04bd4e05-f8d0-4fd1-9d98-83abc35d1609)

### Examples

- Lexical this

`this.name` in arrow function refers to the name of person, because it inherits the context of surrounding function.

![image](https://github.com/user-attachments/assets/e15c6a25-50cb-4a56-ae00-abae896a025f)

`this.name` in regular function has undefined value because it doesn't inherit the context of surrounding function.

![image](https://github.com/user-attachments/assets/72282329-f7f3-4bd4-b787-8f30e959450a)
