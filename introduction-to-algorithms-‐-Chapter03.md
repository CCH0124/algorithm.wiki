##### 3.1-1

> Modify the lower-bound argument for insertion sort to handle input sizes that are not necessarily a multiple of 3.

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

在原書中，通常會用圖 3.1 的方式把陣列分成三等份：

![image](https://github.com/user-attachments/assets/1b9e6587-a96a-4664-8bf6-4fd57806c466)

1. 前 `n/3` 個位置放置數列中最大的 `n/3` 個元素
2. 中間 `n/3` 個位置
3. 最後 `n/3` 個位置

若要把前 `n/3` 個最大值全部移動到最後 `n/3` 個位置，它們至少要在中間 `n/3` 個位置之間移動，每往右移一格，就要執行插入排序的「移動(交換)」操作。於是有

$(\frac{n}{3})(\frac{n}{3}) = \frac{n^2}{9} = \Omega (n^2) $ 的移動量(或反序對數量)，這時插入排序的最壞情況時間複雜度就至少是 $\Omega (n^2)$。

1. 分段並不用剛好 3 的倍數

- 區塊一，約 $\lfloor \frac{n}{3} \rfloor$ 個位置(放最大的 $\lfloor \frac{n}{3} \rfloor$ 個元素)
- 區塊二，約 $\lfloor \frac{n}{3} \rfloor$ 個位置
- 區塊三，剩下元素約 $\lceil \frac{n}{3} \rceil$ 個位置

從上面，不管是 $\lfloor \frac{n}{3} \rfloor$ 或是 $\lceil \frac{n}{3} \rceil$，其數量都至少是 $\approx \frac{n}{3} - 1$

2. 前段最大值要移動到後段
3. 移動次數的下界不變

中間區塊約有 $\lfloor \frac{n}{3} \rfloor$，因此至少要進行 $\lfloor \frac{n}{3} \rfloor$ 次移動(交換)。因此，總移動量(或比較+交換的次數)至少是：

$\lfloor \frac{n}{3} \rfloor \times \lfloor \frac{n}{3} \rfloor = \Omega (n^2)$

即使有些微的整數誤差(非整除)，在大 $n$ 的情況下，這些常數級的誤差都可以忽略，漸近仍然是 $\Omega (n^2)$。

不論 $n$ 是否能被 3 整除，只要把最大值放在大約前 `1/3` 區域，而它們最後要排到後 `1/3` 區域，中間的移動次數就會產生 $\Omega (n^2)$ 的下界。


##### 3.1-2

> Using reasoning similar to what we used for insertion sort, analyze the running time of the selection sort algorithm from Exercise 2.2-2.
