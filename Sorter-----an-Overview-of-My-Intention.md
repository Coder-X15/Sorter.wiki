Welcome to the Sorter wiki!

I call this project 'Sorter' just because it helps in sorting out prime numbers from a set of numbers. I envisaged this idea from a textbook I have.

A particular question was there in it, which is as follows:

_The number of positive n in the range 12 <= n <= 40 such that the product (n - 1)(n - 2) .... 3 * 2* 1 is indivisible by n is:_

On trying to make substitutions in the expression n!/n^2 (__which is, in fact, the simpler form of (n - 1)(n - 2) .... 3 * 2* 1__) using Python, it seemed to generate a list of prime numbers (which is indeed the intended type of numbers that can form the answer to the question). The only exception in the list was 4, which had to be deleted to get the prime numbers only (I didn't check through it fully, so I leave it to you all to evaluate my project). 

On the whole, my intention was to create a prime number filter using gcd and lcm theories as basis, but now that I have ended up in a better conclusion, I don't intend to delete those functions for gcd and lcm (becuase they were also a part of my project; also, maybe they could help you in evaluating the precision of my method), but I'd love to let you all use those functions as well, in your projects or elsewhere, wherever possible.

The functions (which I have put in the MathTools.py file) are as follows:
1) __factorize(x)__ : factorizes 'x' and returns a set of the factors (not prime factors) (return type: set)
2) __hcf(*num) (or you can call gcd(*num))__ : greatest common denominator of the numbers in 'num' (return type: int)
3) __lcm(*num)__ : least common multiple of the numbers in 'num' (return type: int)
4) __factorial(x)__ : returns factorial of 'x' (return type: int)
