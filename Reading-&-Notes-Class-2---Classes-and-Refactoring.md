##Code Review - Creating, exporting, testing! Our first Node Module

Node Module - Validator
`const validator = module.exports = {};`

`validator.isString = function(input) {`
`return typeof input === 'String';`
`}; `

`/**`
`*Method: isString`
`*@params {anything} input - is this input a valid string`
`*@returns {boolean}`
`*/`

Primitive types: things passed by value, not by reference
`(String, Number, Boolean, Null)`

`validator.isValid = function(input, rules) {`
`return rules(input);`
`};`

`const number = 1`

`function isValidNumber(input) {`
`return typeof input === 'number';`
`}`

`validator.isValid(number, isValidNumber) {`

`};`

When your tests are working, create an integration Test
Integration tests are when something starts on the Front End, is passed to the Back and makes its way back to the Front

`$npm run jsdoc`
`$jsdoc -c /docs/config/jsdoc.config.json`

## This (contextual)
This refers to an object, and the scope behind it.

##call method, takes in a number of arguments, able to have a class or object as first argument.

##apply method, takes in a number of arguments, first one being the class or object and the rest as an array that iterates.

##bind method, creates a new function that, when called, has its this keyword set to the provided value, with a given sequence of arguments preceding any provided when the new function is called.

##Functional Programming
-no mutations = no side effects
2+2 = 4, these inputs are never going to change
add(num1, num2) = always be the same
