Exercises

1.2-1 Give an example of an application that requires algorithmic content at the application level, and discuss the function of the algorithms involved.

**CPU Scheduling**

資源有限： CPU 是一種有限的資源，多個程序或進程同時需要使用。
公平性： 為了確保每個程序或進程都能獲得合理的執行時間，需要公平的調度。
效率： 調度算法需要盡可能地提高系統的整體性能，例如吞吐量、響應時間等。

- FCFS (First-Come, First-Served): 先到先服務，按照進程到達系統的順序進行服務。簡單易懂，但可能導致短作業等待時間過長。
- SJF (Shortest Job First): 最短作業優先，總是選擇執行時間最短的作業。可以減少平均等待時間，但需要事先知道每個作業的執行時間。
- Priority Scheduling: 優先級調度，根據每個進程的優先級進行調度。高優先級的進程優先執行，但可能導致低優先級進程餓死。
- Round Robin: 時間片輪轉，給每個進程分配一個固定的時間片，輪流執行。簡單高效，能保證每個進程都能獲得CPU時間。
- Multilevel Queue Scheduling: 多級隊列調度，將進程分為不同的隊列，每個隊列有不同的優先級和調度算法。
- Multilevel Feedback Queue Scheduling: 多級反饋隊列調度，允許進程在不同級別的隊列之間遷移，根據進程的行為動態調整優先級。

**Load Balancing**
流量分流： 當網站流量過大時，單一伺服器可能無法負荷，因此需要將流量分流到多台伺服器上。
資源優化： 透過演算法，能將資源（如CPU、記憶體）更有效地分配給各個伺服器，提高整體系統性能。
高可用性： 當某台伺服器發生故障時，能快速將流量切換到其他伺服器，確保服務不中斷。

- 輪詢（Round Robin）： 將請求依序分配給後端伺服器，簡單易懂但可能導致伺服器負載不均。
- 最少連接（Least Connections）： 將請求分配給連接數最少的伺服器，能有效平衡負載。
- 隨機（Random）： 隨機選擇一台伺服器，適合所有伺服器性能相近的情況。
- 加權輪詢（Weighted Round Robin）： 為每台伺服器設定權重，根據權重比例分配請求，適合不同性能的伺服器。
- 基於 IP 的 Hash： 將客戶端 IP 進行哈希計算，得到一個值，根據這個值選擇固定的伺服器，適合需要保持會話狀態的應用。
- 基於 URL 的 Hash： 將請求的 URL 進行哈希計算，選擇固定的伺服器，適合靜態內容的分散。

1.2-2 Suppose that for inputs of size n on a particular computer, insertion sort runs in $8n^2$ steps and merge sort runs in $64 n lg n$ steps. For which values of n does insertion sort beat merge sort?

目標，要找出讓插入排序的步驟數少於合併排序的 $n$ 值。也就是說，要解不等式 $8n^2 < 64 n log n$。將兩邊同時除以 $8n$ 簡化不等式後得到 $n < 8 log(n)$。當 $n$ 小於大約 43 時，插入排序的效率會比合併排序高。

n | 8 lg n (base = 10)
-- | --
14 | 30.46
41 | 42.86
43 | 43.41
44 | 43.675


在這個特定的情況下，當輸入資料的大小 n 小於 43 時，插入排序的執行速度會比合併排序更快。

1.2-3 What is the smallest value of n such that an algorithm whose running time is $100n^2$ runs faster than an algorithm whose running time is $2^n$ on the same machine?

不等式 $100n^2 < 2^n$，因此，當 $n$ 大於等於 15 時，執行時間為 $100n^2$ 的演算法就會比執行時間為 $2^n$ 的演算法運行得更快。

1.1 For each function $f(n)$ and time $t$ in the following table, determine the largest size n of a problem that can be solved in time $t$, assuming that
the algorithm to solve the problem takes $f(n)$ microseconds.

|            |  1 second  |  1 minute  |   1 hour   |   1 day    |  1 month   |   1 year   | 1 century  |
|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|
|  $lgn$   |$2^{10^6}$|$2^{6 \times 10^{6}}$|$2^{3.6 \times 10^{9}}$|$2^{8.64 \times 10^{10}}$|$2^{2.59 \times 10^{12}}$|$2^{3.15 \times 10^{13}}$|$2^{3.15 \times 10^{15}}$|
|$\sqrt{n}$|$10^{12}$ |$3.6 \times 10 ^{15}$|$1.3 \times 10^{19}$|$7.46 \times 10^{21}$|$6.72 \times 10^{24}$|$9.95 \times 10^{26}$|$9.95 \times 10^{30}$|
|   $n$    |$10^6$|$6 \times 10 ^{7}$|$3.6 \times 10 ^{9}$|$8.64 \times 10 ^{10}$|$2.59 \times 10 ^{12}$|$3.15 \times 10 ^{13}$|$3.15 \times 10 ^{15}$|
|  $nlgn$  |$6.24 \times 10 ^{4}$|$2.8 \times 10 ^{6}$|$1.33 \times 10 ^{8}$|$2.76 \times 10 ^{9}$|$7.19 \times 10 ^{10}$|$7.98 \times 10 ^{11}$|$6.86 \times 10 ^{13}$|
|  $n^2$   |$1000$|$7745$|$60000$|$293938$|$1609968$|$5615692$|$56156922$|
|  $n^3$   |$100$|$391$|$1532$|$4420$|$13736$|$31593$|$146645$|
|  $2^n$   |$19$|$25$|$31$|$36$|$41$|$44$|$51$|
|   $n!$   |$9$|$11$|$12$|$13$|$15$|$16$|$17$|
