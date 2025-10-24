# Algorithm Problems

This repository contains solutions to various algorithm problems implemented in a custom algorithm pseudocode language.

## Problem 1: Sum of Distinct Elements from Two Sets

### Description
This algorithm calculates the sum of elements that are distinct between two sets represented as arrays. It adds elements from the first array that are not in the second, and elements from the second array that are not in the first.

### Algorithm
```
Algorithm SumDistinct(A, B, n, m)
    // A is array of size n, B is array of size m
    sum = 0
    // Add elements from A not in B
    for i = 1 to n do
        found = false
        for j = 1 to m do
            if A[i] == B[j] then
                found = true
                break
            end if
        end for
        if not found then
            sum = sum + A[i]
        end if
    end for
    // Add elements from B not in A
    for j = 1 to m do
        found = false
        for i = 1 to n do
            if B[j] == A[i] then
                found = true
                break
            end if
        end for
        if not found then
            sum = sum + B[j]
        end if
    end for
    return sum
end Algorithm
```

### Example
- A = [3,1,7,9], n=4
- B = [2,4,1,9,3], m=5
- Output: 13 (4+7+2)

## Problem 2: Dot Product and Orthogonality Check

### Description
This problem involves computing the dot product of two vectors and checking if pairs of vectors are orthogonal (dot product equals zero).

### Procedure Version
```
Procedure dot_product(v1, v2, n, ps)
    // v1 and v2 are arrays of size n, ps is output variable
    ps = 0
    for i = 1 to n do
        ps = ps + v1[i] * v2[i]
    end for
end Procedure
```

### Algorithm to Check Orthogonality
```
Algorithm CheckOrthogonality(pairs, n_pairs, n)
    // pairs is array of pairs, each pair has v1 and v2 arrays of size n
    for k = 1 to n_pairs do
        dot_product(pairs[k].v1, pairs[k].v2, n, ps)
        if ps == 0 then
            print "Pair", k, "is orthogonal"
        else
            print "Pair", k, "is not orthogonal"
        end if
    end for
end Algorithm
```

### Function Version
```
Function dot_product_func(v1, v2, n)
    // Returns the dot product
    ps = 0
    for i = 1 to n do
        ps = ps + v1[i] * v2[i]
    end for
    return ps
end Function

Algorithm CheckOrthogonalityFunc(pairs, n_pairs, n)
    for k = 1 to n_pairs do
        ps = dot_product_func(pairs[k].v1, pairs[k].v2, n)
        if ps == 0 then
            print "Pair", k, "is orthogonal"
        else
            print "Pair", k, "is not orthogonal"
        end if
    end for
end Algorithm
