Feel free to correct and edit this page. My understanding of code and languages is rapidly changing. - Caleb

C is a basic structure to access memory and math operations. It is bare bones. Everything in C done uses only a few simple commands that are repeated to make complex structures. If you were building a wall, C would be bricks and mortar.

C++ can be considered **object** oriented C. Objects may be a new concept if you are a new coder, it is subtle thing that took me 3 years to fully wrap my head around. I struggled with them because my Physics and Math training had taught me to think linearly about solving a problem. Object programing means that you bring your **data and** all the **functions** that manipulate the data under one roof the is know as the object.

Suppose I have a spectrum that is an array of 900 numbers. In an object I might assign it like this
`object.data = spectrum`
That object could a have what is known as **method**, a which is function defined to operate on the data. Let's say we have a method called mean, you could then get the mean of the spectrum by entering
`object.mean()`
Or maybe you wrote a method to find the peaks, you access it by using
`object.findPeaks()`

**Object oriented programming is an organizational tool for building ever larger structures**. We might spend weeks writing all the methods to operate on spectra (a specific object is called a **class** which will have its own data and methods specific to itself) but when we are finished we will have the ability to call them up using a few simple commands. This becomes important since we will grow our code to eventually operate the whole CubeSat with a few commands. The CubeSat class will be a superclass that contains all other classes. When we type
`cubeSat.takeData()`
All our hard work will happen seamlessly behind the scenes, monitoring temperature, storing data, changing the integration time, all of it. 

To continue construction metaphor, while C is like working with brick and mortar, C++ takes the wall you build in C, wraps that tool to construct an entire town. By having a class that is walls you can construct a house. By having a house class you construct a subdivision. With a subdivision class you can make can construct a whole town. But even as you build the town, deep down, it is still just brick and mortar.

Python is also object oriented, but it is also happy to let you simply make functions and execute commands in in linear order in the form of scripts. Python can do everything, as soon as I learn a new concept, it is waiting for me somewhere in Python. I think I am in love with Python.