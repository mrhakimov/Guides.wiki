`:l fileName (without .hs)` - to start working with specified file

`:r` - compile?

`:q` - leave GHCI

`ghc --make fileName` - compiles the program

`./fileName` - runs the program

`-- comment` - one line comment in Haskell

`{- blablabla -}` - multiline comment in Haskell

### Data types
`Int` - can store integer numbers from -2^63 to 2^63

```hs
maxInt = maxBound :: Int
minInt = minBound :: Int
```

`Integer` - unbounded (can be as big as memory can hold)

`Float` - single precision floating point numbers

`Double` - has decimals inside of it (has precision up to 11 points)

```hs
bigFloat = 3.999999999999 + 0.000000000005 -- 4.0000000000039995
bigFloat = 3.99999999999 + 0.00000000005 -- 4.00000000004
```

`Bool` - True or False
`Char` - a single characters (')
`Tuple` - list made up of different data types.

```hs
always5 :: Int
always5 = 5 -- it's never going to change, because there is no variables in Haskell and everything is immutable
```

Another stuff:
```hs
sumOfNums = sum [1..1000] -- 500500

addEx = 5 + 4 -- 9
subEx = 5 - 4 -- 1
multEx = 5 * 4 -- 20
divEx = 5 / 4 -- 1.25

modEx = mod 5 4 -- mod is a prefix operator
modEx2 = 5 `mod` 4 -- but we can do it infix

negNumEx = 5 + (-4) -- it's necessar to put brackets if it's an unary operator

num9 = 9 :: Int
sqrtOf9 = sqrt (fromIntegral num9) -- 3.0
```
`fromIntegral :: (Integral a, Num b) => a -> b` - takes Int (which is an instance of Integral) and "makes" it a Num.

If you type `:t sqrt` in GHCI, you'll get something like this:
```hs
sqrt :: Floating a => a -> a
```
The name of this is **type declaration**.

So, `sqrt` expects a `Floating` type, and `Floating` inherit from `Fractional`, which inherits from `Num`, so you can safely pass to `sqrt` the result of `fromIntegral`

### Built-in math functions
`pi` - value of pi

`exp` - exponent

`log` - natural logarithm

`**` - power

`truncate, round, ceiling, floor` - respective functions

```hs
sin, cos, tan, sinh, cosh, tanh, asin, acos, atan, asinh, acosh, atanh
```

```hs
roundVal = round 7.5 -- 8

trueAndFalse = True && False
trueOrFalse = True || False
notTrue = not(True)
```

### Lists
```hs
primeNumbers = [3, 5, 7, 11]

morePrimes = primeNumbers ++ [13, 17, 19, 23, 29] -- ++ - joining two lists

favNums = 2 : 7 : 21 : 66 : [] -- kind of append

multList = [[3, 5, 7], [11, 13, 17]]

morePrimes2 = 2 : morePrimes

lenPrime = length morePrimes2 -- 10

revPrime = reverse morePrimes2

isListEmpty = null morePrimes2

secondPrime = morePrimes2 !! 1 -- taking by index

firstPrime = head morePrimes2

lastPrime = last morePrimes2

primeInit = init morePrimes2 -- all elements except last

first3Primes = take 3 morePrimes2 -- first n elements

removedPrimes = drop 3 morePrimes2 -- last n elements

is7InList = 7 `elem` morePrimes2

maxPrime = maximum morePrimes2

minPrime = minimum morePrimes2

newList = [2, 3, 5]

prodPrimes2 = product newList

zeroToTen = [0..10]

evenList = [2, 4..20] -- the difference of 2 first values defines reminder in arithmetic progression

revEvenList = [20, 18..2]

letterList = ['A', 'C'..'Z']

infinPow10 = [10, 20..]

many2s = take 10 (repeat 2)

many3s = replicate 10 3

cycleList = take 10 (cycle [1, 2, 3, 4, 5])

listTimes2 = [x * 2 | x <- [1..10], x * 3 <= 18]

divisBy9N13 = [x | x <- [1..500], mod x 13 == 0, mod x 9 == 0]

sortedList = sort [3, 1, 2] -- requires import Data.List

sumOfLists = zipWith (+) [1,2,3,4,5] [6,7,8,9,10] -- [7,9,11,13,15]
sumOfLists1 = zipWith (+) [1,2,3,4] [6,7,8,9,10] -- [7,9,11,13]
sumOfLists2 = zipWith (+) [1,2,3,4,5] [6,7,8,9] -- [7,9,11,13]

listBiggetThen5 = filter (< 12) $ filter (> 5) morePrimes2

evensUpTo20 = takeWhile (<= 20) [2,4..]

multOfList = foldl (*) 1 [2,3,4,5] -- левая свертка, третий аргумент - начальное значение
-- foldr - правая свертка

pow3List = [3^n | n <- [1..10]]
pow3List1 = [3**n | n <- [1..10]]

{-
typically for integers
(^) :: (Num a, Integral b) => a -> b -> a

typically for rationals
(^^) :: (Fractional a, Integral b) => a -> b -> a

typically for floating-point numbers
(**) :: Floating a => a -> a -> a
-}

multTable = [[x * y | y <- [1..10]] | x <- [1..10]]
```

### Tuples
```hs
randTuple = (1, "Random Tuple")

bobSmith = ("Bob Smith", 52)

bobsName = fst bobSmith

bobsAge = snd bobSmith

names = ["Bob", "Mary", "Tom"]
addresses = ["123 Main", "234 North", "345 South"]

namesNAddresses = zip names addresses -- zips into tuples
```

### Functions

Using `let` in GHC we can define functions. Another thing that we can do is to create `main` function and we will be able to compile and run our program.

```hs
main = do
	putStrLn "What's your name?"
	name <- getLine
	putStrLn ("Hello, " ++ name)
```