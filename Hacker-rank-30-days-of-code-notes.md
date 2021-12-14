Day 0

3 standard streams (sources - https://en.wikipedia.org/wiki/Standard_streams, https://www.howtogeek.com/435903/what-are-stdin-stdout-and-stderr-on-linux/, https://www.hackerrank.com/challenges/30-hello-world/tutorial)

input stream

stdin - The standard input device, also referred to as stdin , is the device from which input to the system is taken. (ex. keyboard, files, etc.)

output streams

stdout - Text output from the command to the shell is delivered via the stdout (standard out) stream. Not all programs generate output. For example, the file rename command (variously called mv, move, or ren) is silent on success. (ex. terminal, monitor, etc.)

stderr -  Error messages from the command are sent through the stderr (standard error) stream. Standard error is another output stream typically used by programs to output error messages or diagnostics. It is a stream independent of standard output and can be redirected separately.

CS Terms (examples in js)

variable -  A variable is a named reference to a value. That way an unpredictable value can be accessed through a predetermined name. 

   -Var: declares a variable, optionally initializing it to a value.

function - 

class - a class is a collection of variables and functions called methods. A program is a collection of classes. Here is how to declare a javascript class 

// Let's make a function that will accept parameters for our vehicle
function Car(maker, model, color, tireSize) {
// Now we will set the paramaters equal to the different attributes of the car
    this.maker = maker;
    this.model = model;
    this.color = color;
    this.tireSize = tireSize;
// Next we'll make a method that will give a dynamic description of our car
    this.description = function() {

        return "My car is a " + color + " " + maker + " " + model + " with " + tireSize + " inch tires."

    }

}
// Now let's make a new car. I want the car to have these attributes:
let car1 = new Car("Kia", "Soul", "white", 15);
// Now we can print the description of out new vehicle to the console
console.log(car1.description());

// OUTPUT: My car is a white Kia Soul with 15 inch tires.

constructor - function Bird() {
  this.name = "Albert";
  this.color = "blue";
  this.numLegs = 2;
}
/*
This constructor defines a Bird object with properties name, color, and
numLegs set to Albert, blue, and 2, respectively.
Constructors follow a few conventions:
-Constructors are defined with a capitalized name to distinguish them from
other functions that are not constructors.

-Constructors use the keyword this to set properties of the object they will
create. Inside the constructor, this refers to the new object it will create.

-Constructors define properties and behaviors instead of returning a value as
other functions might.
*/

method - 

object - 

stream - 