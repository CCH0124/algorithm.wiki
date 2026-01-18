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

$(\frac{n}{3})(\frac{n}{3}) = \frac{n^2}{9} = \Omega (n^2)$ 的移動量(或反序對數量)，這時插入排序的最壞情況時間複雜度就至少是 $\Omega (n^2)$。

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

第 3.2 節中 $\Theta$-notation 的形式化定義，我們需要證明存在正常數 $c_1, c_2$ 和 $n_0$，使得對於所有 $n \ge n_0$，以下不等式成立：

$$0 \le c_1(f(n) + g(n)) \le \max\{f(n), g(n)\} \le c_2(f(n) + g(n))$$

以下是嚴謹的證明步驟：

1. 前置假設 (Assumptions)

題目給定 $f(n)$ 和 $g(n)$ 為**漸近非負函數 (asymptotically nonnegative functions)**。
這意味著存在一個整數 $n_0$，使得對於所有 $n \ge n_0$，我們有：
$$f(n) \ge 0 \quad \text{且} \quad g(n) \ge 0$$
這是使用漸近符號定義的基礎前提。

2. 證明上界 (Upper Bound) - 尋找 $c_2$

由於 $f(n)$ 和 $g(n)$ 皆為非負數，顯然任一函數的值都不會超過兩者之和：
$$\max\{f(n), g(n)\} \le f(n) + g(n)$$

這在直觀上很容易理解：最大值一定小於等於總和（因為另一項是非負的）。
因此，我們可以選擇 **$c_2 = 1$**。
不等式右半部成立：
$$\max\{f(n), g(n)\} \le 1 \cdot (f(n) + g(n))$$

3. 證明下界 (Lower Bound) - 尋找 $c_1$

我們知道 $f(n) \le \max\{f(n), g(n)\}$ 且 $g(n) \le \max\{f(n), g(n)\}$。
將這兩個不等式相加，我們得到：
$$f(n) + g(n) \le 2 \cdot \max\{f(n), g(n)\}$$

將不等式兩邊同除以 2，得到：
$$\frac{1}{2}(f(n) + g(n)) \le \max\{f(n), g(n)\}$$

這告訴我們，兩函數之和的一半，一定小於等於兩者中的最大值。
因此，我們可以選擇 **$c_1 = \frac{1}{2}$**。
不等式左半部成立：
$$\frac{1}{2}(f(n) + g(n)) \le \max\{f(n), g(n)\}$$

4. 結論 (Conclusion)

綜合上述兩點，對於所有 $n \ge n_0$，我們建立了以下關係：
$$0 \le \frac{1}{2}(f(n) + g(n)) \le \max\{f(n), g(n)\} \le 1(f(n) + g(n))$$

根據 $\Theta$-notation 的定義，只要存在正常數 $c_1 = 1/2$，$c_2 = 1$ 以及 $n_0$，上述不等式即成立。

因此，得證：
$$\max\{f(n), g(n)\} = \Theta(f(n) + g(n))$$

**小結：**
這個證明在工程實務上的意義在於，當我們分析一段程式碼的總執行時間是兩個部分之和（例如 $T(n) = A(n) + B(n)$）時，如果其中一部分顯著主導了另一部分（例如 $A(n)$ 增長得比 $B(n)$ 快），我們通常可以直接說總複雜度就是 $\Theta(A(n))$。這就是為什麼我們常說 $O(n^2 + n) = O(n^2)$ 的數學依據。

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

#### 3.2-4

> Prove Theorem 3.1.

它建立起了 $\Theta$（緊密邊界）、$O$（上界）與 $\Omega$（下界）三者之間的邏輯橋樑。

在工程實務上，這個定理告訴我們：若要證明一個演算法的複雜度是 $\Theta(g(n))$，我們可以分別證明它的最差情況是 $O(g(n))$ 且最佳情況（或下界）是 $\Omega(g(n))$。如果這兩者收斂於同一個函數 $g(n)$，我們就得到了緊密邊界。

以下是 **Theorem 3.1** 的完整證明。

**證明目標：Theorem 3.1**

對於任意兩個函數 $f(n)$ 與 $g(n)$，我們有 $f(n) = \Theta(g(n))$ **若且唯若 (if and only if)** $f(n) = O(g(n))$ 且 $f(n) = \Omega(g(n))$。

** 第一部分：必要性證明 ($\Rightarrow$)**

**假設：** $f(n) = \Theta(g(n))$
**目標：** 證明 $f(n) = O(g(n))$ 且 $f(n) = \Omega(g(n))$

1.  根據 $\Theta$-notation 的定義，若 $f(n) = \Theta(g(n))$，則存在正常數 $c_1, c_2$ 和 $n_0$，使得對所有 $n \ge n_0$：
    $$0 \le c_1 g(n) \le f(n) \le c_2 g(n)$$

2.  我們可以將上述不等式拆解為兩個部分：
    *   **右半部：** $f(n) \le c_2 g(n)$ 對所有 $n \ge n_0$ 成立。
        根據 $O$-notation 的定義，這直接意味著 **$f(n) = O(g(n))$**（這裡的 $c$ 即為 $c_2$）。
    *   **左半部：** $0 \le c_1 g(n) \le f(n)$ 對所有 $n \ge n_0$ 成立。
        根據 $\Omega$-notation 的定義，這直接意味著 **$f(n) = \Omega(g(n))$**（這裡的 $c$ 即為 $c_1$）。

3.  **結論：** 若 $f(n) = \Theta(g(n))$，則必然同時滿足 $O$ 和 $\Omega$ 的條件。得證。

**第二部分：充分性證明 ($\Leftarrow$)**

**假設：** $f(n) = O(g(n))$ 且 $f(n) = \Omega(g(n))$
**目標：** 證明 $f(n) = \Theta(g(n))$

1.  根據 $f(n) = O(g(n))$ 的定義，存在正常數 $c_3$ 和整數 $n_1$，使得對所有 $n \ge n_1$：
    $$0 \le f(n) \le c_3 g(n) \quad \dots \text{(式 1)}$$

2.  根據 $f(n) = \Omega(g(n))$ 的定義，存在正常數 $c_4$ 和整數 $n_2$，使得對所有 $n \ge n_2$：
    $$0 \le c_4 g(n) \le f(n) \quad \dots \text{(式 2)}$$

3.  為了讓 (式 1) 和 (式 2) 同時成立，我們必須取 $n$ 的交集範圍。定義 $n_0 = \max(n_1, n_2)$。
    當 $n \ge n_0$ 時，上述兩個不等式同時有效。

4.  將兩個不等式合併，我們得到：
    $$0 \le c_4 g(n) \le f(n) \le c_3 g(n)$$

5.  這完全符合 $\Theta$-notation 的定義：存在正常數 $c_1 = c_4$，$c_2 = c_3$ 以及 $n_0$，使得不等式成立。

6.  **結論：** 若同時滿足 $O$ 和 $\Omega$ 條件，則 $f(n) = \Theta(g(n))$。得證。

**總結**
綜合上述兩部分的證明，我們確認了 $f(n) = \Theta(g(n))$ 等價於 $f(n) \in O(g(n)) \cap \Omega(g(n))$。

**實務觀點：**
這個定理在分析像 **Insertion Sort（插入排序）** 這樣的演算法時非常有用：
*   我們知道它在最差情況下是 $O(n^2)$。
*   我們也證明了存在某種輸入（逆序排列）需要 $\Omega(n^2)$ 的時間。
*   根據此定理，我們可以精確地說插入排序的**最差情況執行時間**是 $\Theta(n^2)$。


##### 3.2-5

> Prove that the running time of an algorithm is $\theta(g(n))$ if and only if its worst-case running time is $O(g(n))$ and its best-case running time is $\Omega(g(n))$


$\theta(g(n)) = {f(n): 存在正的常數 c_1、c_2 與n_0，使得當 n >= n_0 時，0<= c_1g(n) <= f(n) <= c_2g(n) }$

假設演算法的運行時間是 $T(n)$，且 $T(n) = \theta(g(n))$，然而 $0 \le c_1g(n) \le T(n) \le c_2g(n) $

由於對  $n \ge n_0$ 成立，因此 $0 \le T(n) \le c_2g(n)$，$T(n) = O(g(n))$。 $T(n)$ 的上界是 $O(n)$，換句話說，演算法最壞的情況運行時間是 $O(n)$。

同理 $0 \le c_1g(n) \le T(n)$，所以 $T(n) = \Omega(g(n))$。$T(n)$ 的下界是 $\Omega(g(n))$，換句話說，演算法最佳的情況運行時間是  $\Omega(n)$

##### 3.2-6

>Prove that $o(g(n)) \bigcap \omega(g(n))$ is the empty set


