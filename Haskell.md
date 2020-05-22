`:l fileName (without .hs)` - to start working with specified file

`:r` - compile?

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