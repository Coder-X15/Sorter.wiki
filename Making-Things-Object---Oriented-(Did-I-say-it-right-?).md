But of course, for those who want to use an object and do the tasks (in the `SieveExample.py` file), I have an alternative.
Use the `PrimeNumSieve` object in the module called `Sieve.py` . An exemplar usage of the thing is in the `readme.md` file.
Here's a sample program based on the above object:
``````````````
import Sieve as sieve #importing the sieve object
mysieve  = sieve.PrimeNumSieve(100) # 100 as an arbitary range here
mysieve()
``````````````