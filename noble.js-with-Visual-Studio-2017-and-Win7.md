This page is about how to get noble.js up and running with the following setup:

# Setup
* Windows 7 x64
* Node.js 6.10.3 x86!
* Python 2.7.13 (both x86 and x64)
* Visual Studio 2017
  * Make sure you install the following "Workloads":
  * "Node.js development"
  * "Python development"

Now, before we do anything else: I could not get the native components to work properly with the compiler that comes with VS2017. I could not figure out what the problem was, but it turned out that there is a better way:

# Install the compiler
For compiling the native parts we will have to do this once:
`npm install -g windows-build-tools`
That's it.

# Creating project
* Open VS2017 
* Create a new project from template

It should look something like this:
![node project](https://drive.google.com/file/d/0B55cC50M31_8ek9weWZkbV9CTDQ/view)

Let's start from scratch and create a _"Blank node.js Console Application"_
