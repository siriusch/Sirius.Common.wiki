While .NET has several data structures that deal with distinct items, there is little support for dealing with ranges of items.

## Ranges

Take, for instance, all ASCII uppercase characters A..Z. These are 26 distinct characters, ASCII values 65 to 90 (both inclusive). Naturally, if you wanted to check if a value is in this range, you'd use the lower and upper bound like so:
```cs
if (c >= 'A' && c <= 'Z') ...
```
This is exactly what a simple range is:
```cs
var az = Range<char>.Create('A', 'Z');
if (az.Contains(c)) ...
```

Note that a single range cannot be empty, since its `From` and `To` values are both inclusive to the range.

## Range Sets

Often we have to deal with multiple ranges at the same time. For instance, let's assume we want to have a set of ranges for the ASCII alphanumerics:
```cs
var alphanumeric = Range<char>.Create('A', 'Z') | Range<char>.Create('a', 'z') | Range<char>.Create('0', '9');
if (alphanumeric.Contains(c)) ...
```
The variable `alphanumeric` is now a `RangeSet<char>`. Range sets have some specific properties:
- They are immutable collections of 0..n single ranges.
- The ranges in the set are normalized, no two ranges are directly adjacent or overlapping. 
- The ranges in the set are always in ascending order, so that a binary search can be performed on the contents.

Range sets support several [basic set operations](https://en.wikipedia.org/wiki/Set_(mathematics)#Basic_operations) on them:
- `|` is the union operator. 
- `&` is the intersection operator.
- `^` is the symmetric difference operator.
- `-` is the "subtraction" or relative complement operator.
- `~` is the unary "negation" or complement operator.
Being immutable, all operators produce another range set as the result.

Note that unlike a `HashSet` or similar data structure, the representation of the range set is very compact when dealing with clusters of values. Any data type which is comparable and countable/incrementable can be used with ranges and range sets, which includes (but is not limited to) `char` and all other integral .NET primitives.

## Range Dictionaries

There is also the possibility to associate values to ranges, allowing for a reasonably efficient lookup (O(log2 n))for sparse keys by using a `RangeDictionary`.