# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

[Replace with your explanation of the concept with an analogy]

According to MDN, a function is, a set of statements that performs a task or calculates a value, it should take some input and return an output where there is a relationship between the input and the output.

Analogy: A function is like a store, the store is the main function, and the employees are the functions stored within. Each one has their own specific task and instructions, once called and completed, the function/job ends/termiantes until its called again.

Check out this example: 

```js
// Add your example here
// Declaring function name (What it does), then adding the parameters(placeholders for arguments
// being passed in through calling the function)
const add = (a, b) => {
    // return means that when calling the function the value of it will be sent back,
    // a + b is adding the two parameters which could be any two numeral (or even string)
    // values then sending it back through return.
    return a + b;
};
```

**arrow function** = A newer and more updated way to write a function as opposed to the original, it's shorter and more concise.
It allows for use of implicit returns (skipping return, curly braces, and the keyword function). 

Implicit means to imply something, in this context an implicit return would be a way to imply a return without using return.


**parameter** = Parameters are set when delcaring a function so that when the function is called, you're able to pass in arguments that are then stored in the parameters (variables). This lets you call functions with any numbers or strings, even objects and arrays as long as the function has set parameters to hold them. 

To summarize parameters are variables declared when creating a function, that stores the arguments given when calling a function. This is done to access the values of the arguments in the function.

**code block** = A code block is the code or in other words the instructions inside the function, it comes inbetween the curly braces, {}, 
and it's where the logic and calculations are done before either returning or logging a value, or mutating and array/object.

**return statement** = Return statements end the function when it runs. It immediately exits any loops and stops the rest of the function after it from running if it runs. It tells the function what value to sends back as the output of the function.

**call/invoke** = Calling/Invoking allows for you to run the function, and if it takes in any arguments, state the arguments in the function call. 

A function call looks like functionName(argument1, argument2). 

functionName is where the name of the function would be, and arguments 1 and 2 are where arguments would be stated. 

A short summary or example is, when the function is called, it will use values stored into the parameters from the arguments, to perform its calculations.
