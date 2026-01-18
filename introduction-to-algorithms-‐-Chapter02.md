**2.1-1** 
> Using Figure 2.2 as a model, illustrate the operation of INSERTION SORT on an array initially containing the sequence 〈31, 41, 59, 26, 41, 58〉.

![](https://atekihcan.github.io/CLRS/assets/img/02/2.1-2_insertion_sort.jpg)

**2.1-2** 
> Consider the procedure SUM-ARRAY on the facing page. It computes the sum of the n numbers in array A[1 : n]. State a loop invariant for this procedure, and use its initialization, maintenance, and termination properties to show that the SUM-ARRAY procedure returns the sum of the numbers in A[1 : n].

```
SUM-ARRAY(A, n)
1 sum = 0
2 for i = 1 to n
3   sum = sum + A[i]
4 return sum
```

使用循環不變性時，必須證明三件事:

- 初始: 它在迴圈第一次迭代之前成立
- 維持: 如果它在迴圈的第一次迭代之前成立，它在下一次迭代之前保持成立
- 終止: 迴圈終止，且當它終止，不變性(通常與迴圈終止的原因一起)提供有用的屬性，來協助我們證明演算法是正確的

**Initialization:** 
- 在迴圈開始之前，變數 sum 被初始化為 0
- 這符合我們的迴圈不變式，因為在第一輪迭代之前，還沒有任何元素被加到 sum 中 A(i=0)。

**Maintenance:** In each iteration of the loop, the value A[i] is added to the prior sum. Sum then consists of the sum of the values in the subarray of A[1:i]. Incrementing i thus preserves the loop invariant.
- 假設在第 $i$ 次迭代開始時，迴圈不變式成立，也就是說 sum 包含了 $A[1:i]$ 子數組中的值之和組成
- 在第 $i$ 次迭代中，sum 會加上 $A[i]$。這證明了迴圈不變式在第 $i+1$ 次迭代開始時仍然成立。

**Termination:** When i=n+1 the loop terminates. By the loop invariant we thus have the sum of A[1:n].
- 當 $i=n+1$ 時，循環終止。根據循環不變式，我們得到了 $A[1:n]$ 的和。

**2.1-3** Rewrite the INSERTION-SORT procedure to sort into monotonically decreasing instead of monotonically increasing order.

```
Insertion-Sort (A, n)
for i = 2 to n
  key = A[i]
  j = i - 1
  while j > 0 and A[j] < key
    A[j+1] = A[j]
    j = j - 1
  A[j + 1] = key
```

**2.1-4**  

> Consider the searching problem:
Input: A sequence of n numbers $〈a_1, a_2, … , a_n〉$ stored in array $A[1 : n]$ and a value $x$.
Output: An index $i$ such that $x$ equals $A[i]$ or the special value NIL if $x$ does not appear in $A$.
Write pseudocode for linear search, which scans through the array from beginning to end, looking for x. Using a loop invariant, prove that your algorithm is correct. Make sure that your loop invariant fulfills the three necessary properties.

```
LINEAR-SEARCH(A, n, x)
    for i = 1 to n
        if A[i] == x
            return i
    return NIL
```
**Initialization:** 
- 這符合我們的迴圈不變式，因為在第一輪迭代之前，最初子數組是空的，還沒有任何元素是等於 $x$。

**Maintenance:**
- 在第 $i$ 次迭代中，都會檢查 $A[i]$ 是否等於 $x$。如果是，迴圈終止，否則繼續迭代。因此，如果子陣列 $A[1:i-1]$ 在第 $i$ 次迭代之前不包含 $x$，那麼子陣列 $A[1:i]$ 在下一次迭代之前也不會包含 $x$，除非第 $i$ 次迭代終止迴圈。

**Termination:** 該迴圈有兩個終止條件
- 遍歷至某個 $i$，且該 $A[i] == x$
- 遍歷至最後一個 $i$，且該始終 $A[i] != x$ ，最後回傳 NIL

**2.1-5** 
> Consider the problem of adding two $n$-bit binary integers $a$ and $b$, stored in two $n$-element arrays $A[0 : n – 1]$ and $B[0 : n – 1]$, where each element is either 0 or 1, $a = \Sigma_{i=0}^{n-1} A[i] \cdot 2^{i}$, and $b = \Sigma_{i=0}^{n-1} B[i] \cdot 2^{i}$. The sum $c = a + b$ of the two integers should be stored in binary form in an $(n + 1)$-element array $C[0 : n]$, where $c = \Sigma_{i=0}^{n} C[i] \cdot 2^{i}$. Write a procedure
ADD-BINARY-INTEGERS that takes as input arrays $A$ and $B$, along with the length n, and returns array C holding the sum.

```
ADD-BINARY-INTEGERS (A,B, n)
let C[n+1] be  new  array
let carry be 0
for i = n to 1
  // 只有 0、1，且是二進位
  C[i] = (A[i] + B[i] + carry) mod 2
  carry = (A[i] + B[i] + carry) div 2 // 取 floor
C[1] = carry
return C
```

JAVA 實現如下

```java
    public static List<Integer> addBinary(List<Integer> A, List<Integer> B) {
        var c = new LinkedList<Integer>();
        int carry = 0;
        for (int i = A.size(); i > 0; i--) {
            int num = (A.get(i - 1) + B.get(i - 1) + carry)%2;
            c.addFirst(num);
            carry = (int)Math.floor((A.get(i - 1) + B.get(i - 1) + carry)/2);
        }
        c.addFirst(carry);
        return c;
    }
```

**2.2-1**
> Express the function $n^3/1000 - 100n^2 - 100n + 3$ in terms of $\Theta$-notation.

$\Theta(n^3)$

**2.2-2** 
> Consider sorting $n$ numbers stored in array $A$ by first finding the smallest element of $A$ and exchanging it with the element in $A[1]$. Then find the second smallest element of $A$, and exchange it with $A[2]$. Continue in this manner for the first $n-1$ elements of A. Write pseudocode for this algorithm, which is known as **selection sort**. What loop invariant does this algorithm maintain? Why does it need to run for only the first $n - 1$ elements, rather than for all n elements? Give the best-case and worst-case running times of selection sort in $\Theta$-notation.

```
selection-Sort (A, n)
1 for i = 1 to n - 1
2  min = i
3  for j = i + 1 to n
4    if A[j] < A[min] then
5       min = j
6    end
7  SWAP A[min] and A[i]
```

Loop Invariant:

每一次外層迴圈開始時：子陣列 $A[1:i-1]$ 包含了原始陣列 A 中最小的 $i-1$ 個元素，並且已經排序。

Reason for running only for the first n-1 elements:

在第 $n-1$ 次迭代結束時，陣列中最大的元素會自動被放置在最後一個位置，因此不需要再進行第 $n$ 次迭代。

Best-case running time:

總次數是 $\Sigma_{i=1}^{n-1} n-1$ = $(n-1) + (n-2) + ... + 2 + 1$，等差數列級數為 $\frac{n(n-1)}{2}$。

因此最好的複雜度是: $\Theta({n^2})$

Worst-case running time:

同 Best-case。

分析:

計算偽代碼各行的成本和時間


Line | Cost | Times
-- | -- | --
1 | $c_1$​ | $n$
2 | $c_2​$ | $n−1$
3 | $c_3​$ | $\Sigma_{j=2}^{n} t_j$
4 | $c_4​$ | $\Sigma_{j=2}^{n} (t_j-1)$
5 | $c_5​$ | $\Sigma_{j=2}^{n} (t_j-1)$
6 | $c_6​$ | 0
7 | $c_7$ | $n−1$

$\Sigma_{j=2}^{n-1} t_j$ = $(n-1) + (n-2) + ... + 2 + 1 = \frac{n(n-1)}{2}$

**2.2-3**

>Consider linear search again (see Exercise 2.1-4). How many elements of the input array need to be checked on the average, assuming that the element being searched for is equally likely to be any element in the array? How about in the worst case? Using $\Theta$-notation, give the averagecase and worst-case running times of linear search. Justify your answers.


```
for i = i to A.lenght
  if A[i] == x
    return i
return NIL
```

平均而言，在陣列 A 中找到元素 $x$ 之前，大約會檢查一半的元素。而在最壞的情況下 $x$ 不存在於 A 陣列中，所有元素都需要檢查。運行時間都是 $n$，即 $\Theta({n})$。

**2.2-4**

>How can you modify any sorting algorithm to have a good best-case running time?

**2.3-1**

> Using Figure 2.4 as a model, illustrate the operation of merge sort on an array initially containing the sequence 〈3, 41, 52, 26, 38, 57, 9, 49〉.

```
3, 41, 52, 26  38, 57, 9, 49
3, 41  52, 26  38, 57  9, 49
3  41  52  26  38  57  9 49
3, 41  26, 52  38, 57  9, 49
3, 26, 41, 52  9, 38, 49, 57
3, 9, 26, 38, 41, 49, 52, 57
```

**2.3-2**

> The test in line 1 of the MERGE-SORT procedure reads if $p \geq r$ rather than if $p \neq r$. If MERGE-SORT is called with `p > r`, then the subarray `A[p : r]` is empty. Argue that as long as the initial call of MERGE-SORT(A, 1, n) has `n >= 1`, the test `if p != r` suffices to ensure that no recursive call has `p > r`.

```
MERGE-SORT(A, p, r)
 1 if p ≥ r // zero or one element?
 2    return
 3 q = ⌊(p + r)/2⌋  // midpoint of A[p : r]
 4 MERGE-SORT(A, p, q)  // recursively sort A[p : q]
 5 MERGE-SORT(A, q + 1, r)  // recursively sort A[q + 1 : r]
 6 // Merge A[p : q] and A[q + 1 : r] into A[p : r].
 7 MERGE(A, p, q, r)
```

1. 初始調用

- `n >= 1` 確保陣列非空
- `p == 1`、`r == n`。滿足 `p <= r`

2. 遞迴過程
- 每次遞迴將子序列分成兩個子序列：`A[p:q]` 和 `A[q+1:r]`
- 根據 `q = ⌊(p + r)/2⌋` 的計算方式，可以保證 `p ≤ q < r`。
- 只要 `p != r`，那麼這兩個子序列都不為空，可以繼續遞歸

3. 遞迴終止
- 當 `p >= r` 時，子序列長度是 `0` 或 `1`，且已經有序，不需要再遞迴。
- 由於每次遞迴都會將子序列的長度減半，因此 `p` 和 `r` 的差值會越來越小，但始終保持 `p <= r`。

綜上所述，只要初始呼叫時 `n >= 1`，條件 `if p != r` 就足以保證不會出現 `p > r` 的遞迴呼叫。這是因為這個條件能夠確保每次遞迴時，劃分的兩個子序列都不為空，並且遞迴過程會逐漸縮小子序列的範圍，直到最終達到終止條件。

**2.3-3**
> State a loop invariant for the `while` loop of lines 12–18 of the MERGE procedure. Show how to use it, along with the `while` loops of lines 20–23 and 24–27, to prove that the MERGE procedure is correct.

Initialization:

先證明循環不變性在第一次迭代之前成立。在開始迴圈時，`k = p`、`i = 0` 和 `j = 0`，。此時，還沒有元素被合併到 A 中，子數組 `A[p:k-1]`(`A[p:k-1]` 表示子數組的範圍，而在`while` 循環的每次迭代中，`k` 是目前正在填充的位置。所以 `A[p:k-1]` 表示已經填滿的部分，而 `A[k]` 是即將要填滿的元素。) 是空的。數組 $L[0:n_L-1]$和$R[0:n_R-1]$ 包含了所有待合併的元素。

Maintenance:

證明循環不變性在每次迭代時都能維持。每次迭代時，`L[i]` 和 `R[j]` 中較小的那個元素會被複製到 `A[k]` 中，隨後對應的索引 `i` 或 `j` 會遞增。 `k` 也會遞增，確保 `A[p:k-1]` 總是包含來自 `L` 和 `R` 的 `k-p` 個最小元素，且依序排列。不變式在每次迭代後都成立。

Termination:

當 `L` 或 `R` 中的某一個陣列的所有元素都合併到 `A` 中時，循環終止。此時，`A[p:k-1]` 包含了從 `L` 和 `R` 合併的 `k-p` 個最小元素，且這些元素是有序的。剩餘未合併的元素在另一個陣列 `L` 或 `R` 中，並且它們大於或等於 `A[p:k-1]` 中的所有元素。

while $i < n_L$: 在第 12–18 行的循環結束後，如果 `L` 中仍有剩餘元素，即 $i < n_L$，則這些元素都比已經合併到 `A[p:k-1]` 中的元素大。第 20–23 行的 `while` 迴圈將 `L` 中剩餘的元素複製到 `A` 中。由於 `L` 本身是有序的，且這些剩餘元素大於 `A` 中的已合併元素，最終合併後的陣列仍將保持有序。

while $j < n_R$ 如同 while $i < n_L$。

**2.3-4**

>Use mathematical induction to show that when $n$ is an exact power of 2, the solution of the recurrence
$\begin{equation} T(n)=\left\{\begin{array}{rr}2 & {if n = 2} \\ 2T(n/2)+n &{if n >2} \end{array}\right. \end{equation}$
is $T(n) = n lg n$.

Base Case:

$n = 2$ 根據遞迴關係 $T(2) = 2$

驗證 $T(n) = n lg n$ 在 $n = 2$ 時是否成立: $T(2) = 2 lg 2 = 2 * 1$

歸納假設（Inductive Hypothesis）:
假設公式對於某個 $n = 2^k$，其中 $k >= 1$，即: $T(2^k) = 2^k lg (2^k)$

歸納步驟（Inductive Step）:

需要證明公式適用於 $n = 2^{k+1}$，即需要證明：

$T(2^{k+1}) = 2^{k+1} lg (2^{k+1})$

使用遞迴關聯:

$T(2^{k+1}) = 2T(2^{k}) + 2^{k+1}$

由歸納假設，知道 $T(2^k) = 2^k lg (2^k）$。將其代入遞歸式：

$T(2^{k+1}) = 2(2^k lg (2^k)) + 2^{k+1}$

簡化

$T(2^{k+1}) = 2^{k+1} lg (2^k) + 2^{k+1}$

$lg (2^k) = k$，代入後得到:

$T(2^{k+1}) = 2^{k+1}k + 2^{k+1}$

現在，提取出 $2^{k+1}$:

$T(2^{k+1}) = 2^{k+1}(k+1)$

但是 $k+1 = lg(2^{k+1})$ 所以:

$T(2^{k+1}) = 2^{k+1} lg (2^{k+1})$

這證明了遞迴關係對於 $n = 2^{k+1}$ 成立。

**2.3-5**
> You can also think of insertion sort as a recursive algorithm. In order to sort $A[1 : n]$, recursively sort the subarray $A[1 : n – 1]$ and then insert $A[n]$ into the sorted subarray $A[1 : n – 1]$. Write pseudocode for this recursive version of insertion sort. Give a recurrence for its worst-case running time.

```
Insertion-Sort(A, n)
    if n > 1
        Insertion-Sort(A, n-1)  // 遞迴地排序 A[1..n-1]
        key = A[n]              // 將 A[n] 插入已排序的子數列 A[1..n-1]
        i = n - 1
        while i > 0 and A[i] > key
            A[i + 1] = A[i]     // 將 A[i] 向右移動，為 key 騰出空間
            i = i - 1
        A[i + 1] = key          // 插入 key 到正確的位置
```


基礎情況：當 $n=1$ 時，數列已經排序好，遞迴到此為止。
遞迴情況：若 $n > 1$，則首先遞迴排序子數列 $A[1:n−1]$，然後將第 $n$ 個元素 $A[n]$ 插入到子數列中的正確位置。

Running Time Breakdown:
1. Base Case (n = 1)

$n = 1$，陣列表示已經排列。所以對大小為 1 的陣列進行排序的運行時間是恆定的，即 $T(1) = \Theta(1)$。

2. Recursive Case: $n > 1$

- 對 $A[1:n-1]$ 進行排序需要 $T(n-1)$ 的時間
- 將 $A[n]$ 插入已排序的子陣列需要線性掃描 $A[1:n-1]$，這需要 $\Theta(n)$ 的時間

因此，對大小為 $n$ 的數組進行排序的總運行時間 $T(n)$ 可以表達為：

\\[T(n) = \left\{   
  \begin{array}{lr}    
    \Theta(1) & if n = 1\\     
     T(n-1) + \Theta(1) & if n > 1   
  \end{array} 
\right. 
\\]

透過展開遞迴關係，得到:

$T(n) = T(n-1) + \Theta(n) = T(n-2)+\Theta(n-1) + \Theta(n) = ... = \Theta(1) + \Sigma_{i=2}^{n} \Theta(i)$

$\Sigma_{i=2}^{n} \Theta(i)$ 是一個等差級數，結果是 $\Theta(n^2)$。因此，總時間複雜度是 $T(n) = \Theta(n^2)$

- [Ref](https://atekihcan.github.io/CLRS/02/E02.03-04/)

**2.3-6**
> Referring back to the searching problem (see Exercise 2.1-4), observe that if the subarray being searched is already sorted, the searching algorithm can check the midpoint of the subarray against v and eliminate half of the subarray from further consideration. The binary search algorithm repeats this procedure, halving the size of the remaining portion of the subarray each time. Write pseudocode, either iterative or recursive, for binary search. Argue that the worst-case running time of binary search is $\Theta(lg n)$.

iterative:

```
Binary-Search (A, x)
low = A[1]
high = A[A.length]
while low <= high
  mid = ⌊(low + high ) /2⌋
  if x = mid 
    return mid
  elseif x  > A[mid]
    low = mid + 1
  else 
    high = mid - 1
return NIL
```

recursive:

```
Binary-Search (A,x,low,high)
  if low > high # base case
    return  NIL 
  mid = ⌊(low+high)/2⌋
  if x = A[mid]
    return mid
  elseif x > A[mid]
    Binary-Search (A,x, mid + 1,high)
  else 
    Binary-Search (A,x, low, mid - 1)
```

每次比較後，搜尋範圍會減少一半，搜尋範圍從 $n$ 減少至 $n/2$，接著減少至 $n/4$，然後 $n/8$，以此類推。
- 查找過程最多要執行多少次比較呢？持續將範圍減半，直到範圍只剩下 1 個元素
- 尋找需要執行的比較次數正好是能夠將 $n$ 除以 $2$ 直到剩下 1 個元素的次數。這個次數是 $lg_{2} n$，所以最壞情況下複雜度是 $O(lg n)$

**2.3-7**
> The while loop of lines 5–7 of the INSERTION-SORT procedure in Section 2.1 uses a linear search to scan (backward) through the sorted subarray $A[1 : j – 1]$. What if insertion sort used a binary search (see Exercise 2.3-6) instead of a linear search? Would that improve the overall worst-case running time of insertion sort to $\Theta(n lg n)$?


```
5 while i>0 and A[i]>key
6   A[i+1]=A[i]
7   i=i−1
```
即便在插入排序中使用二分搜尋來找到正確的插入位置，也無法改善插入排序的最壞情況時間複雜度。插入排序的瓶頸在於每次插入操作中需要移動元素的時間，這需要 $O(j)$ 的時間。因此，插入排序的總時間複雜度仍然是 $O(n^2)$，無法降低到 $\Theta(n lg n)$。

該迴圈有兩個目的:
1. 線性搜索，用於掃描排序的子數組以找到鍵的正確位置。該搜索由後至前
2. 將大於 key 的元素向末端移動，將 key 插入到正確的位置


**2.3-8**

>Describe an algorithm that, given a set $S$ of $n$ integers and another integer $x$, determines whether $S$ contains two elements that sum to exactly $x$. Your algorithm should take $\Theta(n lg n)$ time in the worst case.

以暴力破解方式，時間複雜度是 $\Theta(n^2)$

```
TWO-SUM(S, x)
for i = 1 to S.length
  for j = i + 1 to S.length
     if S[i] + S[j] = x
        return true
return false
```

對於一個已經排序的陣列，當使用 binary-search 進行搜尋，其運行效率會是 $\Theta(lg n)$。對於此題目，使用合併排序(Merge sort) 進行排序時間複雜度會是$\Theta(n lg n)$，接著整合 binary search 進行搜尋，來驗證 $S$ 中是否存兩個元素相加後會等於 $x$ 的結果。

```
TWO-SUM(S, x)
  MERGE-SORT(S, 1, S.length)
  for i = 1 to S.length
    index = BINARY-SEARCH(S,  i + 1, S.length - 1, x - S[i])
    if index != -1
      return true
return false
```

```
BINARY-SEARCH(S, left, right, x)
while left <= right
  mid = ⌊(left+ right) /2⌋
  if x = mid 
    return mid
  elseif x  > A[mid]
    left = mid + 1
  else 
    right = mid - 1
return -1
```
1. 排序 $O(n lg n)$
2. 搜尋
- 一次二分搜尋需要 $O(lg n)$
- 元素要被遍歷 $n$ 次，即 $S$ 這個陣列中的元素
- 總時間會是 $n \times O(lg n) = O(n lg n)$

**2-1 Insertion sort on small arrays in merge sort**

> Although merge sort runs in $\Theta(n lg n)$ worst-case time and insertion sort runs in $\Theta(n^2)$ worst-case time, the constant factors in insertion sort can make it faster in practice for small problem sizes on many machines. Thus it makes sense to coarsen the leaves of the recursion by using insertion sort within merge sort when subproblems become sufficiently small. Consider a modification to merge sort in which $\frac{n}{k}$ sublists of length $k$ are sorted using insertion sort and then merged using the standard merging mechanism, where k is a value to be determined.

> a. Show that insertion sort can sort the $\frac{n}{k}$ sublists, each of length $k$, in $\Theta(nk)$ worst-case time.

1. 每個子序列的長度為 $k$。
2. 插入排序在最壞情況下需要 $\Theta(k^2)$ 時間來排序長度為 $k$ 的序列。
3. 有 $\frac{n}{k}$ 個長度為 $k$ 的子序列，因此時間複雜度為 $\frac{n}{k} \cdot \Theta(k^2) = \Theta(nk)$

> b. Show how to merge the sublists in $\Theta(n \log (\frac{n}{k}))$ worst-case time.

合併排序用於合併這些 $\frac{n}{k}$ 個已排序的子序列。假設每個子序列都已經使用插入排序進行排序
1. 合併 $\frac{n}{k}$ 個已排序的子序列，總共有 $n$ 個元素
2. 合併過程的時間複雜度為 $\Theta(n \log (\frac{n}{k}))$，因為
 - $n$ 個元素，合作操作需要進行 $\log(\frac{n}{k})$ 層次的合併
 - 每層的合併操作需要 $\Theta(n)$ 的時間
3. 因此，合併的時間複雜度為 $\Theta(n \log (\frac{n}{k}))$

> c. Given that the modified algorithm runs in $\Theta(nk + n lg(n/k))$ worstcase time, what is the largest value of k as a function of $n$ for which the modified algorithm has the same running time as standard merge sort, in terms of $\Theta$-notation?

修改後的合併排序的總時間複雜度為： $\Theta(nk + n lg(n/k))$ 

為了使其保持與標準合併排序相同的時間複雜度 $\Theta(n \log(n)))$，需要找到一個 $k$ 使得 $\Theta(nk + n \log(n/k)) = \Theta(n \log(n)))$ 

1. 希望 $ nk <= n \log(n)$
2. 共同除以 $n$，得到 $k <= \log(n)$

分析 $\Theta(n \log(\frac{n}{k}))$

1. 要保持 $\Theta(n \log (n))$ 要: $n \log(\frac{n}{k}) <= n \log(n)$
2. 除以 $n$: $\log(\frac{n}{k}) <= \log(n) = \log(n) - \log(k) <= log(n)$
3. 約掉 $\log(n)$ : $-log(k) <= 0$
4. 因此 $k >= 1$

在理論上，選擇 $k = \Theta(\log(n))$是最佳選擇。這使得合併排序的時間複雜度保持在 $\Theta(n log(n))$

> d. How should you choose $k$ in practice?

1. 根據實際測試數據：不同的硬體和編譯器優化可能導致不同的最佳 $k$ 值。通常，$k$ 的值在實際上會取 10 到 50 左右，具體數值可以通過實驗決定。
2. 影響因素：硬體快取特性和 CPU 頻寬也會影響結果。因此，較小的 $k$ 通常更好，因為這樣的排序過程可完全利用插入排序的快取優勢。

2-2 Correctness of bubblesort

Bubblesort is a popular, but inefficient, sorting algorithm. It works by repeatedly swapping adjacent elements that are out of order. The  procedure BUBBLESORT sorts array $A[1 : n]$.

```
BUBBLESORT(A, n)
 1 for i = 1 to n – 1
 2  for j = n downto i + 1
 3     if A[j] < A[j – 1]
 4        exchange A[j] with A[j – 1]
```


> a. Let A' denote the array A after BUBBLESORT(A, n) is executed. To prove that $ A'[1] <= A'[2] <= A'[3] <= ... <= A'[n]$. In order to show that BUBBLESORT actually sorts, what else do you need to prove?

循環不變性(loop invariant) 和正確性

> The next two parts prove inequality (2.5).
>  b. State precisely a loop invariant for the **for loop** in lines 2–4, and prove that this loop invariant holds. Your proof should use the structure of the loop-invariant proof presented in this chapter.

在每次 for 迴圈的迭代開始時，子陣列 $A[j...n]$ 包含原本在 $A[j...n]$ 中的元素，但順序可能有所不同，且其中的第一個元素是這些元素中最小的。

Initialization:

在內層迴圈的第一次迭代前，$j=n$。此時，子陣列中最大的元素可能尚未移動，但透過第 3 行的比較與交換，確保 $A[j] >= A[j−1]$。初始 $A[n]$ 是子數組的最小元素。

Maintenance: 

在內層迴圈的每次迭代中，相鄰的元素進行比較 $A[j]$ 和 $A[j−1]$，若 $A[j−1]$ 大於 $A[j]$ 則交換。這確保當前未排序的最大元素逐步移動到子陣列的末尾。

Termination: 

當 `j=i+1` 時，內層迴圈結束，子陣列 `A[i]` 到 `A[n]` 中的最大值已經被「冒泡」到 `A[n]` 的位置。


> c. Using the termination condition of the loop invariant proved in part (b), state a loop invariant for the for loop in lines 1–4 that allows you to prove inequality (2.5). Your proof should use the structure of the loop-invariant proof presented in this chapter.

在每次外層迴圈開始時，子陣列 `A[1]` 到 `A[i−1]` 是已排序的，且它們包含了原始陣列中最小的 `i−1` 個元素。

Initialization:

起初，子陣列 A[1…i−1] 是空的，顯然這是子陣列中最小的元素，且排序。

Maintenance: 

從第 (b) 部分可知，內層迴圈執行完後，$A[i]$ 將是子陣列 $A[i...n]$ 中的最小元素。在外層迴圈的開始，$A[1…i−1]$ 包含所有小於 $A[i…n]$ 的元素，並且這些元素是排序的。因此，在外層迴圈執行完後，子陣列 $A[1…i]$ 將包含所有小於 $A[i+1…n]$ 的元素，並且這些元素是排序的。簡而言之，在外層迴圈的每次迭代結束時，內層迴圈確保未排序部分的最大值被移動到正確的位置，並縮小未排序的子陣列範圍。

Termination: 

當 `i=A.length` 時，迴圈終止。此時，整個陣列 $A[1...n]$ 包含所有元素，並且它們是排序的。

> What is the worst-case running time of BUBBLESORT? How does it compare with the running time of INSERTION-SORT?

最壞情況出現在輸入陣列是反序時，需要進行最大次數的比較與交換。

- 內層迴圈在每次外層迭代中執行 $n−i$ 次。
- 總迭代次數為： $\sum^{n-1}_{i=1}(n-i) = \frac{n(n-1)}{2}$。因此，最壞情況時間複雜度為 $O(n^2)$。

INSERTION-SORT 的最壞情況時間複雜度也是 $O(n^2)$，同樣發生在輸入陣列為反序時。不過，在幾乎已排序的情況下，INSERTION-SORT 效率更高，因為它透過`移動`元素來減少交換次數，而 BUBBLESORT 會頻繁`交換`相鄰元素，導致效率較低。

**2-3 Horner 法則的正確性**

You are given the coefficents $a_0, a_1, a_2, ..., a_n$ of a polynomial $P(x) = \sum^{n}_{k=0} a_k x^k = a_0 + a_1x + a_2x^2 + ... + a_{n-1}x^{n-1} + a_nx^n$  and you want to evaluate this polynomial for a given value of x. Horner’s rule says to evaluate the polynomial according to this parenthesization: $ P(x) = a_0 + x(a_1 + x(a_2 + ... + x(a_{n-1}+xa_n)...))$

The procedure HORNER implements Horner’s rule to evaluate $P(x)$, given the coefficients $a_0, a_1, a_2,... , a_n$ in an array $A[0 : n]$ and the value
of $x$.

```
 HORNER(A, n, x)
 1 p = 0
 2 for i = n downto 0
 3    p = A[i] + x · p
 4 return p
```

> a. In terms of $Θ$-notation, what is the running time of this procedure?

在 HORNER 中，迴圈從 $i=n$ 運行到 $i=0$，總共執行 $n+1$ 次迭代。在每次迭代中，有一個乘法和一個加法操作。因此，該程式的運行時間是 $O(n)$。

> b. Write pseudocode to implement the naive polynomial-evaluation algorithm that computes each term of the polynomial from scratch. What is the running time of this algorithm? How does it compare with HORNER?

```
NAIVE_POLYNOMIAL_EVALUATION(A, n, x)
1: p = 0
2: for i = 0 to n
3:     term = A[i]
4:     for j = 1 to i
5:         term = term * x
6:     p = p + term
7: return p
```

在此算法中，外層迴圈從 $i=0$ 到 $i=n$，內層迴圈從 $j=1$ 到 $j=i$。因此，執行的操作次數為：

$\sum^{n}_{i=0}i = \frac{n(n+1)}{2}$

著運行時間是 $O(n^2)$

與 HORNER 的比較：

- HORNER 的運行時間是 $O(n)$，因為它只需要 $n+1$ 次基本操作。
- 原始算法的運行時間是 $O(n^2)$。HORNER 的性能明顯優於原始算法，特別是當 $n$ 很大時。

> c. Consider the following loop invariant for the procedure HORNER: At the start of each iteration of the for loop of lines 2–3, $p = \sum^{n-(i+1)}_{k=0} A[k+i+1] \cdot x^k$ Interpret a summation with no terms as equaling 0. Following the structure of the loop-invariant proof presented in this chapter, use this loop invariant to show that, at termination, $p = \sum^{n}_{k=0}A[k] \cdot x^k$


Initialization:

在迴圈開始前，$i=n$，此時 $p=0$。依據不變式公式，當 $i=n$ 時，沒有項計算，因此 $p=0$ 是正確的。

Maintenance:

在每次迭代中，HORNER 更新 $p$ 的公式為：$p = \sum^{n-(i+1)}_{k=0} A[k+i+1] \cdot x^k$

更新後的新值變為：

$p = A[i] + x \cdot (\sum^{n-(i+1)}_{k=0} A[k+i+1] \cdot x^k)$

這可以展開為：

$p = A[i] + \sum^{n-1}_{k=1} A[k+i] \cdot x^k$

因此，不變式在每次迭代後仍然成立。


Termination:

當迴圈終止時，`i=−1`。根據不變式公式，$p$ 的值將是：

$p = \sum^{n}_{k=0}A[k] \cdot x^k$

這正是多項式 $P(x)$ 的值。因此，HORNER 正確地計算了多項式值。

**2-4 逆序**

Let $A[1 : n]$ be an array of n distinct numbers. If $i < j$ and $A[i] > A[j]$, then the pair `(i, j)` is called an inversion of `A`.

> a. List the five inversions of the array 〈2, 3, 8, 6, 1〉.

- (1, 5)
- (2, 5)
- (3, 5)
- (4, 5)
- (3, 4)

> b. What array with elements from the set {1, 2, … , n} has the most inversions? How many does it have?

`{1, 2, … , n}` 這是元素。會有最多的逆序情況是完全逆序即 $n , n−1  ..., 2, 1$。這時，每個元素都比其右側的所有元素大。因此，總反序對數為： $\sum_{i=1}^{n-1} i = \frac {n(n-1)} {2}$

> c. What is the relationship between the running time of insertion sort and the number of inversions in the input array? Justify your answer.

```
Insertion-Sort (A, n)
for i = 2 to n
  key = A[i]            // 取得當前元素
  j = i - 1             // 從前一個元素開始比較
  while j > 0 and A[j] > key  // 如果前面的元素比 key 大
    A[j+1] = A[j]       // 將 A[j] 向右移動
    j = j - 1           // 向前移動
  A[j + 1] = key        // 插入 key
```
`while` 迴圈的運行次數等於 `key` 需要向左移動的次數，也就是 `key` 之前比它大的數量。 這些較大的數正是與 `key` 形成的反序對數量。

插入排序的運行時間與反序對數量密切相關，因為：

- 插入排序在排序時，每次遇到反序對時，必須進行一次交換。
- 如果陣列已排序（即沒有反序），插入排序的時間為 $O(n)$。
- 如果陣列是完全逆序（即最多反序），則插入排序的時間為 $O(n^2)$。
- 一般情況下，插入排序的時間與反序對數量成正比，為 $O(n+k)$，其中 $k$ 是反序對的數量。

因此，插入排序的最壞時間複雜度是 $O(n^2)$，而如果反序對較少，它可以更快。

> d. Give an algorithm that determines the number of inversions in any  permutation on n elements in $Θ(n lg n)$ worst-case time. (Hint: Modify merge sort.)

[geeksforgeeks | inversion-count-in-array-using-merge-sort](https://www.geeksforgeeks.org/inversion-count-in-array-using-merge-sort/)


```java
    public static int countInversions(int[] arr, int left, int right) {
        if (left >= right) return 0;
        int middle = (left + right) / 2;
        var l = countInversions(arr, left, middle);
        var r = countInversions(arr, middle + 1 , right);
        return l + r + mergeCountInversions(arr, l, middle, right);

    }

    public static int mergeCountInversions(int[] arr, int left, int mid, int right) {
        int l = mid - left + 1;
        int r = right - mid;
        int[] leftTemp = new int[l];
        int[] rightTemp = new int[r];
        for (int i = 0; i < l; i++) {
            leftTemp[i] = arr[left + i];
        }
        for (int i = 0; i < r; i++) {
            rightTemp[i] = arr[mid + 1 + i];
        }
        int i = 0;
        int j = 0;
        int inversions = 0;
        int k = left;
        while (i < l && j < r) {
            if (leftTemp[i] <= rightTemp[j]) {
                arr[k] = leftTemp[i];
                i++;
            } else {
                arr[k] = rightTemp[j];
                j++;
                inversions = mid - i + 1;
            }
            k++;
        }
        return inversions;
    }
```

