## What is LFR?

LFR is a hardware description language (HDL) that allows the designer to synthesize the microfluidic designs automatically from a text-based description of the hardware architecture.

## How is it different from a programming language?

A programming language helps you write the program while an HDL enables you to write what the computer's capability is.

## LFR 101

Here's a quick learning guide for writing LFR code

### Step 1: Define the module

Every architecture description starts with a module; modules are meant to describe the architecture of the device; they can be nested, instantiated, and reused multiple times to describe a single design. However, one needs to have at least 1 module to describe the top level of the design. Ignore `<input>, <output> , <control>` for now.

```
module XXX(<input> , <output>, <control>);

     Body of the description goes here

endmodule

```

### Step 2 - Declare the I/O

As you have seen above, when describing a module one must describe the inputs and outputs to the module. LFR currently has 3 kinds of I/O types:

| Type    	| Description                                                            	|
|---------	|------------------------------------------------------------------------	|
| finput  	| Describes all the fluids/flows that will go into the module            	|
| foutput 	| Describes all the fluids/flows that will go out of the module          	|
| control 	| Describes all the control signals that regulate the flow of the liquid 	|

So to declare the type of the I/O you're providing, it would be good to first declare the I/O variables in the module header and then explicitly declare the type associated with the variable first thing in the body of the module. Here's an example of such an explicit declaration:

```
module one_to_one(in, out);

    finput in;
    foutput out;
    
    ...

```

### Step 3 - Specify how they interact/connect with each other

Today, during the demo we are only going to support connections and not interactions. That means that you would be able to describe how the fluid networks can scale connect with each other. Some examples of what you can create are shown in the presentation. Here's how we go about doing it.

In order to connect any two fluid-objects, we need to use the `assign` statement. What the `assign` statement does is that it creates a relationship that tells the LFR compiler that the fluid-objects, storage-objects and I/O-objects are connected with each other in the designs. This is the most fundamental way of describing these relationships. Here's an example that builds on the simple I/O example shown earlier.

```
module one_to_one(in, out);

    finput in;
    foutput out;

    // The assign operator is making the connection here
    assign out = in;

endmodule

```




