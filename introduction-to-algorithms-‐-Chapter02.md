**2.1-1** Using Figure 2.2 as a model, illustrate the operation of INSERTION SORT on an array initially containing the sequence 〈31, 41, 59, 26, 41, 58〉.

![](https://atekihcan.github.io/CLRS/assets/img/02/2.1-2_insertion_sort.jpg)

**2.1-2** Consider the procedure SUM-ARRAY on the facing page. It computes the sum of the n numbers in array A[1 : n]. State a loop invariant for this procedure, and use its initialization, maintenance, and termination properties to show that the SUM-ARRAY procedure returns the sum of the numbers in A[1 : n].

```
SUM-ARRAY(A, n)
1 sum = 0
2 for i = 1 to n
3   sum = sum + A[i]
4 return sum
```

**Solution:** Initialization: Before the loop, sum=0 which is the sum of the first 0 elements of A(i=0).

**Maintenance:** In each iteration of the loop, the value A[i] is added to the prior sum. Sum then consists of the sum of the values in the subarray of A[1:i]. Incrementing i thus preserves the loop invariant.

**Termination:** When i=n+1 the loop terminates. By the loop invariant we thus have the sum of
 A[1:n].

