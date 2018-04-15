# Welcome to the Javascript-hoisting-and-try-catch- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-variable-hoisting-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-IFFE-and-local-scopes-/wiki)
***

Variable [hoisting](https://www.w3schools.com/js/js_hoisting.asp) in Javascript describes the usage of variables within a scope. Javascript´s variables are _function-scoped_ rather _than block-scoped_.

One exception regarding to block scoping is _**try...catch**_:

```javascript
function anyFunction()
{
	var anyVariable = 0;
		
	try 
	{
	   throw "an exception"; 
	}
	catch (anyVariable) 
	{
	   anyVariable  = 100;
	}
	
	console.log(anyVariable);//Outputs 0
}
```
In the code above the variable _**anyVariable**_ is used as an exception handler for the _**catch**_ statement. 
In consequence the variable will not take the assigned value of 100 within that _**catch**_ block.
To achieve the new assignment, _**catch**_ needs a different variable for error handling. For example:
```javascript
//This listing contains only the changed aspect from the first listing above
	catch (err) 
	{
	   anyVariable  = 100;
	}

```

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-hoisting-and-try-catch-/blob/master/wiki_images/Figure1.JPG)

The program works as follows:
1. A **random number** between 10 and 1000 is generated.
2. The User can guess with the help of two options in what **interval** the number lies.
3. The **result** of guessing will be updated. 
4. If wanted a **new random number** can be generated.
5. The **failed guessings** will be counted within a catch block, but should fail to do so.

To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.