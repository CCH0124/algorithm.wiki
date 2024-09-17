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

**Solution:** Initialization: 
- 在迴圈開始之前，變數 sum 被初始化為 0
- 這符合我們的迴圈不變式，因為在第一輪迭代之前，還沒有任何元素被加到 sum 中 A(i=0)。

**Maintenance:** In each iteration of the loop, the value A[i] is added to the prior sum. Sum then consists of the sum of the values in the subarray of A[1:i]. Incrementing i thus preserves the loop invariant.
- 假設在第 $i$ 次迭代開始時，迴圈不變式成立，也就是說 sum 包含了 $A[1:i]$ 子數組中的值之和組成
- 在第 $i$ 次迭代中，sum 會加上 $A[i]$。這證明了迴圈不變式在第 $i+1$ 次迭代開始時仍然成立。

**Termination:** When i=n+1 the loop terminates. By the loop invariant we thus have the sum of A[1:n].
- 當 $i=n+1$ 時，循環終止。根據循環不變式，我們得到了 $A[1:n]$ 的和。
