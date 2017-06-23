# Welcome to the apparatus wiki 🎉!

## What is Apparatus?

Apparatus is a security framework to facilitate security analysis in IoT systems. To make the usage of the Apparatus framework easier I created the ASTo app (ASTo stands for Apparatus Software Tool).

## How can I use it?

A requirement to use ASTo is knowledge of the Apparatus framework. If you have the time and patience the best way to understand the framework is to read some research papers that were written about it. If not, you can always read the wiki.

1. [Apparatus: Reasoning About Security Requirements in the Internet of Things](http://link.springer.com/chapter/10.1007/978-3-319-39564-7_21)
1. [ASTo: A Tool for Security Analysis of IoT Systems](http://www.panaousis.com/papers/mavropoulos2017asto.pdf)

Some of the features of ASTo have not been published yet, but I will try to add them as documentation here.

# The architecture of ASTo

ASTo was designed with modularity and extendability in mind. Each script does a specific function.

As with any electron application the first file that is being executed is the `main.js`. In the `main.js` load the `index.html` which functions as the home page of the app.

## The `graphs` directory

## The `style` directory

## The `src` directory