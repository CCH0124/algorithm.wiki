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

經典選擇排序演算法，做法如下：

1. 對每個位置 $i=1$ 到 $n−1$：
- 在尚未排好序的那一段 $i$ 至 $n$ 中，找出最小值的位置
- 與當前位置 $i$ 的元素交換

2. 最後 $i = n$ 的元素，不用處理，因為那時整個陣列已排好序了

虛擬碼如下:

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

1. 最外層迴圈，從 $i=1$ 到 $i = n−1$，總共執行了 $n−1$ 次迭代。
2. 內層迴圈尋找最小值。

對於第 $i$ 回合，需要在子陣列 $A[i...n]$ 搜尋最小值，需要比較的次數大約是 $(n−i)$ 次

3. 總比較次數

$(n-1)+(n-2)+(n-3)+...+1 = \frac{(n-1)(n)}{2} = O(n^2)$

無論資料初始排列如何（最好、最壞的或平均情況），選擇排序在第 $i$ 回合都要檢視 $n−i$ 個元素，以找出最小值。選擇排序的比較次數在所有情況下皆為 $O(n^2)$。

##### 3.1-3

> Suppose that $\alpha$ is a fraction in the range $0 < \alpha < 1$ . Show how to generalize the lower-bound argument for insertion sort to consider an
 input in which the $\alpha n$ largest values start in the first $\alpha n$ positions. What additional restriction do you need to put on $\alpha$ ? What value of $\alpha$ maximizes the number of times that the $\alpha n$ largest values must pass through each of the middle $(1 – 2\alpha)n$ array positions?

若前 $\alpha n$ 是最大值，而最終要把它們排到後 $\alpha n$ 的位置，那麼它們必須穿過中間那一段長度為 $n-2(\alpha n) = (1 -2\alpha) n$ 的陣列位置。每搬動一次，就對應插入排序裡的一次內迴圈移動，累積下來的總搬移數就可證明 $\Omega (n^2)$ 的下界。

若要中間區段不至於長度為 0 或負數，必須保證 $1-2 \alpha \gt 0$，即 $\alpha < \frac{1}{2}$

假設前 $\alpha n$ 放最大值，這些值最終要排到陣列後方 $\alpha n$ 的位置。中間有 $(1 - 2\alpha)n$ 個位置，每個最大值都必須經過這些位置。那總搬移次數至少可達

$\alpha n \times (1-2\alpha)n = \alpha(1-2\alpha)n^2$。因為 $\alpha$ 和 $(1-2\alpha)$ 是常數階($\alpha < \frac{1}{2}$)，所以可得到 $\Omega (n^2)$

若要 $\alpha n$ 最大值的搬移次數最極端，可以考慮要最大化 $\alpha (1-2\alpha)$。另

$f(\alpha) = \alpha(1-2\alpha) = \alpha - 2\alpha^2$，微分後 $f'(\alpha) = 1 - 4\alpha$。

當  $\alpha = 1/4$ 時 $f(\alpha)$ 為最大值，

##### 3.2-1

> Let $f(n)$ and $g(n)$ be the asympotically nonnegative functions. Using the basic definition of 
$\theta$-notation, prove that max ${f(n),g(n)} = \theta(f(n)+g(n))$.

$\theta(g(n)) = {f(n): 存在正的常數 c_1、c_2 與n_0，使得當 n >= n_0 時，0<= c_1g(n) <= f(n) <= c_2g(n) }$

在本題中，會是 $ 0 <= c_1(f(n)+g(n)) <= max{f(n),g(n)} <= c_2(f(n)+g(n))$。

1. 證明上界

證明 $max{f(n),g(n)} <= c_2(f(n)+g(n))$

推導，對任何非負函數 $f(n),g(n)$ 而言，下式必為真 $max{f(n), g(n)} <= f(n) + g(n)$

因此，我們可以取 $c_2 = 1$，以及 $n_0 = 1$，或任意固定數，便有：

$max{f(n), g(n)} <= 1 \dots (f(n) + g(n))$，也就是 $max{f(n), g(n)} <= O (f(n) + g(n))$

2. 證明下界

證明 $max{f(n),g(n)}>=c_1(f(n)+g(n))$

同樣，對任何非負函數 $f(n),g(n)$ 而言，會有 $f(n)+g(n)<=2 max{f(n),g(n)}$，可得到

$max{f(n),g(n)}>= \frac{1}{2} (f(n)+g(n))$

我們可以令 $c_1 = \frac{1}{2}$，$n_0 = 1$，便能保證當 $n >= n_0$ 時: $max{f(n), g(n)} >= \frac{1}{2}(f(n)+g(n)<)$，即 $max{f(n),g(n)}= \Omega (f(n)+g(n))$

3. 綜合以上

$max{f(n),g(n)}= \theta (f(n)+g(n))$。因為我們找到了對應的常數  $c_1 = \frac{1}{2}$、$c_2=1$ 與合適的 $n_0$，滿足漸近上界和下界的要求。

##### 3.2-2

>Explain why the statement, "The running time of algorithm A is at least $O(n^2)$,"if meaningless.

$O(g(n)) = {f(n): 存在正的常數 c 與 n_0，使得當 n>= n_0 時，0<=f(n)<=cg(n)}$

$A = O(n^2)$，`at least` 誤用，「至少(at least)」暗示我們想描述的是下界，但 $O$ 是一個上界

##### 3.2-3

>$2^{n+1} = O(2^n)$ 嗎 ? $2^{2n} = O(2^n)$ 嗎

1. $2^{n+1} = O(2^n)$

$2^{n+1} = 2 \cdot 2^n = 2^{n+1}$，這表示 $2^{n+1}$ 比 $2^n$ 多了一個常數因子 2。

$O$ 定義，必須找出正的常數 $c$ 與 $n_0$，使得對所有 $n \ge n_0$，$2^{n+1} \le c \cdot 2^n$。令 $c = 2$，同時 $n_0 = 1$，就保證 $2 \cdot 2^n \le 2 \cdot 2^n$，於是 $2^{n+1} \le 2 \times 2^n$，多所有 $n \ge 1$ 成立。固可以得到 $2^{n+1} = O(2^n)$

2.  $2^{2n} = O(2^n)$

$2^{2n} = (2^n)^2 = 4^n$，其比 $2^n$ 成長更快。

$2^{2n} \le c \cdot 2^n$，$n \ge n_0$。兩邊同除 $2^n$ 得，$2^n \le c$。對大 $n$ 來說，$2^n$ 會無限增長，無法被 $c$ 常數壓住。因此，找不到 $c$ 與 $n_0$，無法滿足 $O(2^n)$

##### 3.2-5

> Prove that the running time of an algorithm is $\theta(g(n))$ if and only if its worst-case running time is $O(g(n))$ and its best-case running time is $\Omega(g(n))$


$\theta(g(n)) = {f(n): 存在正的常數 c_1、c_2 與n_0，使得當 n >= n_0 時，0<= c_1g(n) <= f(n) <= c_2g(n) }$

假設演算法的運行時間是 $T(n)$，且 $T(n) = \theta(g(n))$，然而 $0 \le c_1g(n) \le T(n) \le c_2g(n) $

由於對  $n \ge n_0$ 成立，因此 $0 \le T(n) \le c_2g(n)$，$T(n) = O(g(n))$。 $T(n)$ 的上界是 $O(n)$，換句話說，演算法最壞的情況運行時間是 $O(n)$。

同理 $0 \le c_1g(n) \le T(n)$，所以 $T(n) = \Omega(g(n))$。$T(n)$ 的下界是 $\Omega(g(n))$，換句話說，演算法最佳的情況運行時間是  $\Omega(n)$

##### 3.2-6

>Prove that $o(g(n)) \bigcap \omega(g(n))$ is the empty set


