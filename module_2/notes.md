# Module 2 Boolean Functions and Gate Logic

In computers, all the things are represented by logics, such as true(1) or false(0).

## Boolean Operations

x ^ y (x AND y)
if both of the inputs are true, output is true

x | y | AND
0 | 0 | 0
0 | 1 | 0
1 | 0 | 0
1 | 1 | 1

x | y (x OR y)
if one of the input is true, output is true

x | y | OR
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 1

!x (Not x)

x | NOT
0 | 1
1 | 0

We can Combine Boolean Expressions.
E.g. NOT(0 OR (1 AND 1)) = NOT(0 OR 1) NOT(1) = 0

Boolean Functions
We can use like x, y, and z variables to represent general expressions.
E.g. f(x, y, z) = (x AND y) OR (NOT(x) AND z) - Formula

** Truth Table ** 
x | y | z | f
0 | 0 | 0 | 0
0 | 0 | 1 | 1
0 | 1 | 0 | 0
0 | 1 | 1 | 1
1 | 0 | 0 | 0
1 | 0 | 1 | 0
1 | 1 | 0 | 1
1 | 1 | 1 | 1

Boolean Identities

- (x AND y) = (y AND x) -
                         |-> Commutative Laws
- (x OR y) = (y OR x)   -

- (x AND (y AND z)) = ((x AND y) AND z)  -
                                         |-> Associative Laws
- (x OR (y OR z)) = ((x OR y) OR z)      -

- (x AND (y OR z)) = (x AND y) OR (x AND z)  -
                                              |-> Distributive Laws
- (x OR (y AND z)) = (x OR y) AND (x OR z)   -

- NOT(x AND y) = NOT(x) OR NOT(y) -
                                   |-> DeMorgan's Laws
- NOT(x OR y) = NOT(x) AND NOT(y) -

Boolean Algebra
e.g. NOT(NOT(x) AND NOT(x OR y)) = (De Morgan Law)
	 NOT(NOT(x) AND (NOT(x) AND NOT(y))) = (Associative Law)
	 NOT(NOT(x) AND NOT(x) AND NOT(y)) = (Idempotence)
	 NOT(NOT(x) AND NOT(y)) = (De Morgan Law)
	 NOT(NOT(x)) OR NOT(NOT(y)) = (Double Negation)
	 x OR y

or Using Truth Table
	x | y |
	0 | 0 | 0
	0 | 1 | 1
	1 | 0 | 1
	1 | 1 | 1
= x OR y 

Now Given Truth table How to change it to Boolean Functions?

x | y | z | f
0 | 0 | 0 | 1 <- (NOT(x) AND NOT(y) AND NOT(z))
0 | 0 | 1 | 0                                OR
0 | 1 | 0 | 1 <- (NOT(x) AND y AND NOT(z))
0 | 1 | 1 | 0                                OR
1 | 0 | 0 | 1 <- (x AND NOT(y) AND NOT(z))  
1 | 0 | 1 | 0
1 | 1 | 0 | 0
1 | 1 | 1 | 0

Write the equations for the output is equal to 1 and then or all of those equations

(NOT(x) AND NOT(y) AND NOT(z)
                            OR
(NOT(x) AND y AND NOT(z))
                            OR
(x AND NOT(y) AND NOT(z))  
			=
(NOT(x) AND NOT(z)) OR (x AND NOT(y) AND NOT(z))
 			=
(NOT(x) AND NOT(z)) OR (NOT(y) AND NOT(z))
			=
NOT(z) AND (NOT(x) OR NOT(y))

How to find the shortest formula?

Any boolean function can be represented using an expression containing AND, OR and NOT operations.

How can we Proof Any boolean function can be represented using an expression containing AND and NOT operations?

Proof:
	(x OR y) = NOT(NOT(x) AND NOT(y))

we cant build anything without AND and NOT. But there is another gate called NAND which can build all other gates only using this gate.

x | y | NAND
0 | 0 | 1
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0

(x NAND y) = NOT(x AND y)


Any boolean function can be represented using an expression containing NAND operations.

Proof:
1. NOT(x) = (x NAND x)
2. (x AND y) = NOT(x NAND y)

## Logic Gates
- A technique for implementing Boolean Functions using logic gates
- Logic gates:
	* Elementary (Nand, And, Or, Not, ...)
	* Composite (Mux, Adder,...)

Nand
			 	    ------
				    |     )
              a-----|      )
gate diagram:	    |       )0---- out
			  b-----|	   )
				    |     )
                    ------

functional specification: if (a == 1 and b == 1) then out = 0 else out = 1.


And
			 	    ------
				    |     )
              a-----|      )
gate diagram:	    |       )---- out
			  b-----|	   )
				    |     )
                    ------

if (a == 1 and b == 1) then out = 1 else out = 0

And
			 	    ------
				    )     )
              a----- )      )
gate diagram:	      )      )---- out
			  b----- )	   )
				    )     )
                    ------

if (a == 1 or b == 1) then out = 1 else out = 0

Not
					  |\
					  | \
gate diagram: in------| |o---- out
					  | /
					  |/

if (in == 0) then out = 1 else out = 0

HDL
before writting HDL, draw a gate diagram and then use that to HDL

Xor.hdl
CHIP Xor {
	IN a, b;
	OUT out;

	PARTS:
	Not (in=a, out=nota);
	Not (in=b, out=notb);
	And (a=a, b=notb, out=aAndnotb);
	And (a=nota, b=b, out=notaAndb);
	Or (a=aAndnotb, b=notaAndb, out=out);
}

There are common hdls:
- VHDL
- Verilog
- Many more HDLs...

This course HDL similar in spirit to other HDLs, minimal and simple

## Hardware Simulation

Use HDL code to simulate using hardware simulator(interactive)
and write another file called test script and test the HDL code (called script based)
with/without output and compare files

### Script-based Simulatoin

Xor.tst
load Xor.hdl, //loading hdl file
output-file Xor.out, // create an empty outputfile
compare-to Xor.cmp, // like the result we want 
output-list a b out; // list the names of the pins whose values will be written to the file
set a 0, set b 0, eval, output;
set a 0, set b 1, eval, output;
set a 1, set b 0, eval, output;
set a 1, set b 1, eval, output;

benefits:
- Automatic Testing

# Multi-Bit Buses

array of bis = buses
			 ----------
16 bit a-----| 16-bit  |
			 | adder   |---out 16 bit
16 bit b-----|         |
			 ----------

HDL
CHIP Add16 {
	IN a[16], b[16];
	OUT out[16];

	PARTS:
		...
}

CHIP Add3Way16 {
	IN first[16], second[16], third[16];
	OUT out[16];

	PARTS:
		Add16(a=first, b=second, out=temp);
		Add16(a=temp, b=third, out=out);

}

CHIP And4Way {
	IN a[4];
	OUT out;

	PARTS:
		AND(a=a[0], b=a[1], out=t01);
		AND(a=t01, b=a[2], out=t012);
		AND(a=t012, b=a[3], out=out);
}

CHIP And4 {
	IN a[4], b[4];
	OUT out[4];

	PARTS:
		AND(a=a[0], b=b[0], out=out[0]);
		AND(a=a[1], b=b[1], out=out[1]);
		AND(a=a[2], b=b[2], out=out[2]);
		AND(a=a[3], b=b[3], out=out[3]);
}

buses can be composed from sub-buses
...
IN lsb[8], msb[8], ...
...
Add16(a[0..7]=lsb, a[8..15]=msb, b=..., out=...);
Add16(..., out[0..3]=t1, out[4..15]=t2);

# Multiplexor

					  |\
gate diagram:  a------| \
                      | |---- out
gate diagram:  b------| /
					  |/|
						|
						|
					   sel

if (sel == 0)
	out=a
else
	out=b

a|b|sel|out|       |sel|out|
0|0|  0|  0|       |0  |  a|
0|1|  0|  0|       |1  |  b|
1|0|  0|  1|
1|1|  0|  1|
0|0|  1|  0|
0|1|  1|  1|
1|0|  1|  0|
1|1|  1|  1|

2 way multiplexor enalbes selecting and outputting.

Example: using mux logic to build a programmble gate

AndMuxOr
if(sel==0)
	out = (a And b)
else
	out = (a Or b)

a|b|sel|out|
0|0|  0|  0|
0|1|  0|  0|
1|0|  0|  0|
1|1|  0|  1|
0|0|  1|  0|
0|1|  1|  1|
1|0|  1|  1|
1|1|  1|  1|

Mux.hdl
CHIP AndMuxOr {
	IN a, b, sel;
	OUT out;

	PARTS:
		AND (a=a, b=b, out=andOut);
		AND (a=a, b=b, out=orOut);
		Mux (a=andOut, b=orOut, sel=sel, out=out);
}

Demultiplexor

if (sel==0)
	{a,b}={in, 0}
else
	{a,b}={0, in}

in|sel|a|b|
 0|  0|0|0|
 0|  1|0|0|
 1|  0|1|0|
 1|  1|0|1|

Real World Example of Mux and Demux
![Real World Example of Mux and Demux](real_world_mux_demux.png)
