# 作業系統 Chapter 7：Synchronization Examples（同步範例）筆記

> **教材**：*Operating System Concepts*, 10th ed.（Silberschatz, Galvin, Gagne）
> **投影片**：Mei-Ling Chiang 教授，暨南大學資管系（2026/12/01，共 61 頁）
> **筆記說明**：
> - 英文專有名詞第一次出現時以「**English（中文）**」標示，文末有完整詞彙表。
> - 標示「📌 投影片例子」者出自投影片；標示「💡 補充例子」或「💡 補充」者是為了幫助理解另外加的比喻或說明，不在投影片內。
> - 標示「⚠️」者是投影片中疑似筆誤或需要留意的地方。
> - 本章大量使用**第 6 章**的工具：`wait()`／`signal()`（semaphore）、mutex lock、monitor、condition variable。不熟的話建議先複習第 6 章。

---

## 目錄

- [0. 本章要回答的問題](#0-本章要回答的問題)
- [7.1 經典同步問題](#71-經典同步問題-classical-problems-of-synchronization)
- [7.1.1 Bounded-Buffer Problem](#711-bounded-buffer-problem有界緩衝區問題)
- [7.1.2 Readers-Writers Problem](#712-readers-writers-problem讀者寫者問題)
- [7.1.3 Dining-Philosophers Problem](#713-dining-philosophers-problem哲學家用餐問題)
- [7.2 Kernel 內的同步](#72-kernel-內的同步-synchronization-within-the-kernel)
- [7.3 POSIX 同步](#73-posix-同步-posix-synchronization)
- [7.4 Java 的同步](#74-java-的同步-synchronization-in-java)
- [7.5 其他做法](#75-其他做法-alternative-approaches)
- [重點整理](#重點整理)
- [容易混淆的觀念對照](#容易混淆的觀念對照)
- [作業（Homework）](#作業homework)
- [英中詞彙總表](#英中詞彙總表)

---

## 0. 本章要回答的問題

| 問題 | 中文 | 對應章節 |
|---|---|---|
| What are the **classical synchronization problems**? | 有哪些**經典同步問題**？怎麼用 semaphore／monitor 解？ | 7.1 |
| How do **Windows** and **Linux** synchronize inside the kernel? | Windows、Linux 的 kernel 怎麼做同步？ | 7.2 |
| What synchronization tools does **POSIX (Pthreads)** provide? | POSIX 提供哪些同步工具？ | 7.3 |
| What synchronization tools does **Java** provide? | Java 提供哪些同步工具？ | 7.4 |
| Are there approaches other than locks? | 除了鎖之外還有什麼做法？ | 7.5 |

**本章目標（Chapter Objectives）**：
- 檢視幾個經典的 **process synchronization problem（行程同步問題）**：**bounded-buffer（有界緩衝區）**、**readers-writers（讀者寫者）**、**dining philosophers（哲學家用餐）**。
- 描述 **Linux** 與 **Windows** 用來解決同步問題的具體工具。
- 說明如何用 **POSIX** 和 **Java** 解決行程同步問題。
- 用 POSIX 和 Java API 設計並開發同步問題的解法。

**本章大綱**：7.1 Classical Problems of Synchronization → 7.2 Synchronization within the Kernel → 7.3 POSIX Synchronization → 7.4 Synchronization in Java → 7.5 Alternative Approaches → 7.6 Summary

> 💡 補充：第 6 章教「**工具**」（mutex、semaphore、monitor），第 7 章教「**怎麼用這些工具解題**」，以及「**真實系統提供了哪些工具**」。考試最常考的是 7.1 的三個經典問題——**每個 semaphore 的初始值和意義、`wait`／`signal` 的位置與順序**一定要會默寫。

---

## 7.1 經典同步問題 (Classical Problems of Synchronization)

- 這些經典問題是一大類 **concurrency-control problem（並行控制問題）** 的代表範例。
- 幾乎**每一個新提出的同步機制**都會拿它們來測試。
- 本章的解法使用 **semaphore** 做同步（這是傳統的做法）。

三個問題：
1. **7.1.1 The Bounded-Buffer Problem（有界緩衝區問題）**
2. **7.1.2 The Readers-Writers Problem（讀者寫者問題）**
3. **7.1.3 The Dining-Philosophers Problem（哲學家用餐問題）**

> ⚠️ 投影片第 4 頁有一行不完整的文字「and semaphores are used for synchronization in our solutions.」，意思是：本章的解法用 semaphore 做同步。

---

## 7.1.1 Bounded-Buffer Problem（有界緩衝區問題）

常被用來展示**同步基本元件（synchronization primitives）** 的威力。也就是第 3、6 章的 **producer-consumer problem（生產者－消費者問題）**。

### 設定 ⭐⭐

- 緩衝池（pool）有 **n 個 buffer**，每個能放一個 item。
- 三個 semaphore：

| Semaphore | 初始值 | 意義 |
|---|---|---|
| **`mutex`** | **1** | 對 buffer pool 的存取提供**互斥** |
| **`empty`** | **n** | 計算**空的** buffer 數量 |
| **`full`** | **0** | 計算**滿的**（有資料的）buffer 數量 |

共享資料：
```c
typedef {...} item;
item buffer[BUFFER_SIZE];
semaphore full, empty, mutex;
// initially, full = 0; empty = n; mutex = 1;
```

> 💡 補充：記憶法——**一開始 buffer 全空**，所以 `empty = n`、`full = 0`；`mutex = 1` 是二元 semaphore 當鎖用。`empty + full` 在沒人正在操作時永遠等於 n。

### Producer 與 Consumer ⭐⭐

> 📌 投影片先給一個**挖空**的版本（第 7 頁）讓學生填，再給答案（第 8 頁）。

| Producer process | Consumer process |
|---|---|
| `while (TRUE) {` | `while (TRUE) {` |
| `    // produce an item in nextp` | `    wait(full);` |
| `    wait(empty);` | `    wait(mutex);` |
| `    wait(mutex);` | `    // remove an item from buffer to nextc` |
| `    // add nextp to buffer` | `    signal(mutex);` |
| `    signal(mutex);` | `    signal(empty);` |
| `    signal(full);` | `    // consume the item in nextc` |
| `}` | `}` |

**怎麼讀**：
- **Producer**：先確定**有空位**（`wait(empty)`，沒空位就睡），再鎖住 buffer（`wait(mutex)`），放進去，解鎖，然後告訴大家「**多了一個滿的**」（`signal(full)`）。
- **Consumer**：先確定**有東西**（`wait(full)`，沒東西就睡），再鎖住 buffer，拿出來，解鎖，然後告訴大家「**多了一個空位**」（`signal(empty)`）。
- 兩者是**對稱**的：producer 消耗 empty、產生 full；consumer 消耗 full、產生 empty。

> ⚠️ 投影片第 8 頁 consumer 最後一行是 `} while`，多了 `while`（從 `do { } while` 改寫時留下的），應該只有 `}`。

### ⭐ 為什麼 `wait(empty)` 一定要在 `wait(mutex)` 前面？

> 💡 補充例子：如果 producer 寫成**先 `wait(mutex)` 再 `wait(empty)`**：
>
> | 步驟 | 動作 | 狀態 |
> |---|---|---|
> | 1 | buffer 已經滿了（empty = 0） | |
> | 2 | Producer：`wait(mutex)` → 拿到鎖 | mutex = 0 |
> | 3 | Producer：`wait(empty)` → empty = 0，**睡覺**（手上還拿著 mutex！） | |
> | 4 | Consumer：`wait(full)` → 通過 | |
> | 5 | Consumer：`wait(mutex)` → mutex = 0，**睡覺** | |
>
> Producer 在等 consumer 騰出空位，consumer 在等 producer 放開鎖 → **deadlock**！
> 原則：**先等「資源數量」的 semaphore，再拿「互斥鎖」**；拿著鎖的時候不要去等可能要很久的東西。
>
> 至於最後兩個 `signal` 的順序對調（先 `signal(full)` 再 `signal(mutex)`），**不會**造成錯誤，只是被叫醒的 consumer 可能還要再等一下 mutex。

> 💡 補充例子：**自助餐檯的保溫盤**——檯子上有 n 個盤位。廚師（producer）要先看到有空盤位才端菜過去，客人（consumer）要先看到有菜才去夾；而同一時間只能一個人站在檯子前面（mutex）。

---

## 7.1.2 Readers-Writers Problem（讀者寫者問題）

### 問題描述 ⭐

- 一個**資料庫（database）** 被多個並行的 process 共享。
- **Reader（讀者）**：只讀資料。**多個 reader 可以同時讀**（讀不會改資料，互不影響）。
- **Writer（寫者）**：會修改資料。**writer 必須獨佔（exclusive access）**——writer 寫的時候，其他 reader 和 writer 都不能存取。

| 同時存取 | 可以嗎？ |
|---|---|
| Reader ＋ Reader | ✅ |
| Reader ＋ Writer | ❌ |
| Writer ＋ Writer | ❌ |

> 📌 投影片圖示：一個 shared database，好幾個 R 同時在裡面讀；W 只能一個一個進去。

> 💡 補充例子：**公告欄**——很多人可以同時站在前面看（reader），但有人要換海報（writer）時，必須等大家都看完、而且換的時候不讓人看，也不能兩個人同時換。

### 兩種變形：誰比較優先？⭐⭐

| 變形 | 優先權 | 規則 | 可能 starvation 的是 |
|---|---|---|---|
| **First readers-writers problem（第一讀者寫者問題）** | **Readers 優先** | 除非 writer **已經拿到**存取權，否則 reader **不應該因為有 writer 在等而等待**其他 reader 讀完 | **Writer** |
| **Second readers-writers problem（第二讀者寫者問題）** | **Writers 優先** | 只要有 writer **在等**，**新的 reader 就不能開始讀** | **Reader** |

**兩種解法都可能造成 starvation（飢餓）**。

> 📌 投影片圖示：
> - **Writers have higher priorities**：資料庫中有 R 在讀，一個 W 在等；後面來的 R 全部也要排在 W 後面等（新 reader 不能進）。
> - **Readers have higher priorities**：資料庫中有 R 在讀，W 在等；新來的 R **可以直接進去讀**，W 繼續等——只要 reader 源源不絕，W 就永遠進不去。

### First Readers-Writers Problem 的解法（Readers 優先）⭐⭐⭐

共享資料：
```c
semaphore mutex, rw_mutex;   // initially mutex = 1, rw_mutex = 1
int read_count;              // initially read_count = 0
```

| 變數 | 初始值 | 用途 |
|---|---|---|
| **`read_count`** | 0 | 記錄**目前有幾個 process 正在讀** |
| **`mutex`** | 1 | 更新 `read_count` 時的**互斥**（保護 read_count） |
| **`rw_mutex`** | 1 | ① writer 的**互斥** semaphore；② 也給**第一個進入**或**最後一個離開**的 reader 使用 |

> 💡 補充：`rw_mutex` 是「**資料庫的門鎖**」，`mutex` 是「**read_count 計數器的鎖**」，兩個是不同層次的東西。

#### 📌 投影片的逐步推導（第 15–19 頁）

投影片用挖空填答的方式，一步一步把 reader 的程式補完整。每一步都有它的問題，理解為什麼錯比背答案更重要。

**第 1 步（第 15 頁）：reader 和 writer 都直接用 `rw_mutex`**
```c
/* Reader */                     /* Writer */
wait(rw_mutex);                  wait(rw_mutex);
    // reading                       // writing
signal(rw_mutex);                signal(rw_mutex);
```
> 💡 問題：互斥是對了，但 **reader 之間也互斥**，一次只能一個人讀，失去「多個 reader 同時讀」的好處。

**第 2 步（第 16 頁）：加上 `read_count++`／`read_count--`**
> 💡 問題：`read_count` 是共享變數，多個 reader 同時 `++`／`--` 會有 **race condition**（第 6 章的 `counter++` 問題）；而且每個 reader 仍然都等 `rw_mutex`，還是一次只能一個人讀。

**第 3 步（第 17 頁）：用 `mutex` 保護 `read_count`**
```c
wait(mutex);  read_count++;  signal(mutex);
```
> 💡 問題：`read_count` 安全了，但每個 reader 還是都去等 `rw_mutex`，仍然一次只能一個人讀。

**第 4 步（第 18 頁）：只有「第一個 reader」等 `rw_mutex`、「最後一個 reader」放 `rw_mutex`，但 `if` 寫在 `mutex` 外面**
```c
wait(mutex);
read_count++;
signal(mutex);
if (read_count == 1)      // ← 在 mutex 外面檢查
    wait(rw_mutex);
```
> 💡 問題：檢查 `read_count` 時沒有保護，會出錯。例如：
>
> | 步驟 | 動作 | read_count |
> |---|---|---|
> | 1 | Writer 正在寫（持有 rw_mutex） | 0 |
> | 2 | R1：`read_count++` | 1 |
> | 3 | R2：`read_count++` | 2 |
> | 4 | R1：檢查 `read_count == 1`？是 2 → **不等 rw_mutex，直接去讀** | |
> | 5 | R2：檢查 `read_count == 1`？是 2 → **也直接去讀** | |
>
> **Reader 和 writer 同時存取資料庫**，互斥被破壞！（離開時的 `read_count == 0` 檢查也有同樣問題。）

**第 5 步（第 19 頁，正確答案）：`if` 也放進 `mutex` 保護的範圍內** ⭐⭐⭐

```c
/* Reader process */
while (true) {
    wait(mutex);
    read_count++;
    if (read_count == 1)      // 我是第一個 reader
        wait(rw_mutex);       // 幫所有 reader 把門鎖上（擋 writer）
    signal(mutex);

        /* reading is performed */

    wait(mutex);
    read_count--;
    if (read_count == 0)      // 我是最後一個 reader
        signal(rw_mutex);     // 把門打開，讓 writer 進來
    signal(mutex);
}
```

```c
/* Writer process */
while (true) {
    wait(rw_mutex);
        /* writing is performed */
    signal(rw_mutex);
}
```

> 💡 補充例子：**會議室**——第一個進會議室的人把門口牌子翻成「使用中」（`wait(rw_mutex)`），之後進來的人看到裡面已經有人在開會，直接進去就好；最後一個離開的人把牌子翻回「空閒」（`signal(rw_mutex)`）。牌子是給 writer（要來整理會議室的清潔人員）看的。
> 但只要一直有人在會議室裡，牌子就一直是「使用中」——**清潔人員（writer）可能永遠進不去**，這就是 writer starvation。

#### 📌 投影片補充：writer 在 CS 中、有 n 個 reader 在等時

- **1 個** reader 排在 **`rw_mutex`**（投影片寫 `rw_wrt`）上：它是「第一個 reader」，`read_count` 變成 1 後去等 `rw_mutex`，**而且它手上還拿著 `mutex`**。
- **n − 1 個** reader 排在 **`mutex`** 上：因為第一個 reader 拿著 `mutex` 在睡，其他 reader 連 `read_count++` 都做不了。
- Writer 執行 `signal(rw_mutex)` 時，可能恢復「**正在等的 reader 們**」，或「**一個正在等的 writer**」——**由 scheduler 決定**。

> ⚠️ 投影片第 20 頁寫 `rw_wrt`，這是舊版課本的變數名稱（第 9 版之前叫 `wrt`），就是本章的 **`rw_mutex`**。

> 💡 補充：為什麼第一個 reader 拿著 `mutex` 睡覺不會死結？因為 writer 不需要 `mutex`，它寫完會 `signal(rw_mutex)` 把第一個 reader 叫醒，第一個 reader 再 `signal(mutex)`，其他 reader 就能依序進來。

### Reader-Writer Locks（讀寫鎖）⭐

讀者寫者問題和它的解法被**一般化**，在某些系統上提供 **reader-writer lock（讀寫鎖）**：
- 取得 reader-writer lock 時要**指定模式**：**read（讀）** 或 **write（寫）**。
- **多個 process 可以同時以 read mode 取得鎖**；
- 但**只有一個 process** 能以 write mode 取得鎖（writer 需要獨佔）。

> 💡 補充：讀寫鎖最適合的情況——
> 1. 很容易分辨哪些 process 只讀、哪些會寫的程式；
> 2. **reader 比 writer 多很多**的程式（建立讀寫鎖的成本比 semaphore 或 mutex 高，要靠「多個 reader 同時讀」賺回來）。
>
> 實際 API：Pthreads 的 `pthread_rwlock_rdlock()`／`pthread_rwlock_wrlock()`、Java 的 `ReentrantReadWriteLock`、Linux kernel 的 `rwlock_t`。

---

## 7.1.3 Dining-Philosophers Problem（哲學家用餐問題）

### 問題描述 ⭐

📌 投影片：
- 幾位**哲學家（philosopher）** 一生只做兩件事：**思考（thinking）** 和 **吃飯（eating）**。
- 他們坐在一張**圓桌**旁，用**筷子（chopsticks）** 吃中國菜。
- 每兩位哲學家之間**只放一根筷子**（5 位哲學家、5 根筷子），中間有一碗飯。
- 哲學家**一次只能拿起一根筷子**，**拿到兩根**才開始吃。
- 吃完後**放下兩根筷子**，開始思考。
- 思考時**不跟別人互動**。

這個問題是「**在多個 process 之間配置多個資源，而且不能 deadlock、不能 starvation**」的簡單代表。

> 📌 投影片編號：哲學家 P0–P4，筷子 R0–R4。哲學家 i 的左手邊是 `chopstick[i]`，右手邊是 `chopstick[(i+1) % 5]`。

### 7.1.3.1 Semaphore 解法（會死結）⭐⭐

- **每根筷子用一個 semaphore 表示**，拿筷子 = `wait()`，放筷子 = `signal()`。
- 共享資料：一碗飯（資料集）、`semaphore chopstick[5];`，**初始值全部為 1**。

```c
/* Philosopher i */
while (true) {
    wait(chopstick[i]);               // 拿左邊
    wait(chopstick[(i + 1) % 5]);     // 拿右邊
        /* eat */
    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);
        /* think */
}
```

- ✔ 保證**相鄰的兩位哲學家不會同時吃**（他們共用一根筷子）。
- ✘ **可能造成 deadlock！**

#### 📌 投影片例子：Deadlock Situation

**五位哲學家同時肚子餓，同時拿起左邊的筷子**：
- P0 拿 R0、P1 拿 R1、P2 拿 R2、P3 拿 R3、P4 拿 R4。
- 接著每個人都去拿右邊的筷子——但右邊的筷子都在鄰居手上。
- **每個人都拿著一根、等著另一根** → 全部永遠等下去。

> 💡 補充：用第 8 章的四個必要條件來看——筷子不能共用（mutual exclusion）、拿著一根等另一根（hold and wait）、不能搶別人手上的筷子（no preemption）、P0→P1→P2→P3→P4→P0 形成環（circular wait）。四個全成立，所以死結。

### 解決死結的補救方法（Possible Remedies）⭐⭐

| 方法 | 做法 | 破壞了哪個條件（💡 補充） |
|---|---|---|
| **(1) 最多 4 人同時上桌** | 最多允許 **4 位**哲學家同時坐在桌邊 | 5 根筷子分給 4 人，**至少有一人能拿到兩根**，吃完放下後別人就能繼續 → 打破 circular wait |
| **(2) 兩根都能拿才拿** | 只有**兩根筷子都可以用**時，才允許拿起筷子（**拿筷子這個動作必須在 critical section 中做**） | 打破 **hold and wait**（不會拿著一根等另一根） |
| **(3) 不對稱解法（asymmetric solution）** | **奇數號**哲學家先拿**左邊**再拿**右邊**；**偶數號**哲學家先拿**右邊**再拿**左邊** | 打破 **circular wait**（不可能每個人都拿著同一個方向的筷子） |

> 📌 投影片圖示（第 27 頁）：只讓 P0–P3 四人上桌。即使四人都先拿起左邊的筷子（R0–R3），**R4 還空著**，P3 可以拿到 R4 開始吃（eating）；P3 吃完放下 R3、R4，P2 就能吃……依序都能吃到。

> 💡 補充例子：方法 (1) 可以用一個 **counting semaphore `seats = 4`** 實作：哲學家先 `wait(seats)` 才去拿筷子，吃完放下筷子後 `signal(seats)`。

> 💡 補充：這三種方法都**只解決 deadlock**，**不保證沒有 starvation**。

### 7.1.3.2 Monitor 解法 ⭐⭐⭐

**Deadlock-free（無死結）** 的解法，採用投影片補救方法 (2) 的限制：**哲學家只有在兩根筷子都可以拿時，才拿起筷子**。

每位哲學家 i 這樣使用：
```
DiningPhilosophers dp;     // 所有 process 共用的 monitor instance

dp.pickup(i);
    ...
    eat
    ...
dp.putdown(i);
```

#### Monitor 程式

```
monitor DiningPhilosophers
{
    enum {THINKING, HUNGRY, EATING} state[5];   // 每位哲學家的狀態
    condition self[5];                           // 每位哲學家自己的等待佇列

    void pickup(int i) {
        state[i] = HUNGRY;
        test(i);                     // 看看自己能不能吃
        if (state[i] != EATING)
            self[i].wait();          // 不能吃就在自己的 condition 上等
    }

    void putdown(int i) {
        state[i] = THINKING;
        // test left and right neighbors
        test((i + 4) % 5);           // 左邊鄰居現在能吃了嗎？
        test((i + 1) % 5);           // 右邊鄰居現在能吃了嗎？
    }

    void test(int i) {
        if ((state[(i + 4) % 5] != EATING) &&    // 左邊鄰居沒在吃
            (state[i] == HUNGRY) &&              // 自己肚子餓
            (state[(i + 1) % 5] != EATING)) {    // 右邊鄰居沒在吃
            state[i] = EATING;
            self[i].signal();                    // 叫醒自己（如果在等的話）
        }
    }

    initialization_code() {
        for (int i = 0; i < 5; i++)
            state[i] = THINKING;
    }
}
```

**重點說明**：

| 元素 | 說明 |
|---|---|
| **`state[5]`** | 三種狀態：**THINKING、HUNGRY、EATING**。哲學家 i 只有在**左右鄰居都不在 EATING** 時，才能把自己設成 EATING |
| **`self[5]`** | condition variable。讓哲學家 i **肚子餓卻拿不到筷子時延後（delay）自己** |
| **`(i + 4) % 5`** | 左邊鄰居（等於 i − 1，但避免負數）。例：i = 0 時左邊是 4 |
| **`(i + 1) % 5`** | 右邊鄰居 |
| **`test()`** | **不是 entry function**（不是給外面呼叫的），只在 monitor 內部用 |
| **`putdown()` 裡的兩次 `test()`** | 放下筷子後，**幫鄰居檢查**：如果鄰居正在餓、而且他的另一邊也沒人在吃，就讓他吃並叫醒他 |

> 📌 投影片圖示：P4 P0 P1 P2 P3 排成一列，標示 `(i-1)  i  (i+1)` 對應 `(i+4)%5  i  (i+1)`。

> ⚠️ 投影片第 30 頁 `test()` 裡寫 `self[i].signal;`，少了括號，應為 `self[i].signal();`。

**這個解法的結果**：
- ✔ **沒有兩個鄰居同時在吃**
- ✔ **沒有 deadlock**（拿筷子是「兩根一起拿」，而且在 monitor 裡互斥地檢查）
- ✘ **仍然可能 starvation**

> 💡 補充例子：**為什麼還會 starvation？** 假設 P1 和 P3 輪流吃得很頻繁：
>
> | 時間 | P1 | P2 | P3 |
> |---|---|---|---|
> | t1 | EATING | HUNGRY（左邊 P1 在吃 → 等） | THINKING |
> | t2 | EATING | HUNGRY | EATING（P2 右邊也在吃） |
> | t3 | THINKING（放下，test(2) → P3 在吃，不行） | HUNGRY | EATING |
> | t4 | EATING（又餓了，P0、P2 都沒在吃 → 吃） | HUNGRY | THINKING（放下，test(2) → P1 在吃，不行） |
> | … | 一直重複 | **永遠等不到兩邊同時沒人吃** | |
>
> P2 的左右兩邊**交錯地**一直有人在吃，P2 就會一直餓下去。

> 💡 補充：一個簡單的 trace——五人都在 THINKING，P0 `pickup(0)`：
> 1. `state[0] = HUNGRY`；`test(0)`：P4、P1 都不在吃 → `state[0] = EATING`，`self[0].signal()`（沒人在等，沒效果）。
> 2. `state[0] == EATING`，不用 wait → P0 開始吃。
> 3. 這時 P1 `pickup(1)`：`state[1] = HUNGRY`；`test(1)`：左邊 P0 在吃 → 條件不成立 → `self[1].wait()`，P1 睡覺。
> 4. P0 吃完 `putdown(0)`：`state[0] = THINKING`；`test(4)`（P4 不是 HUNGRY，不動）；`test(1)`：P0 不在吃、P1 HUNGRY、P2 不在吃 → `state[1] = EATING`，`self[1].signal()` → **P1 被叫醒**，從 `self[1].wait()` 之後繼續，開始吃。

---

## 7.2 Kernel 內的同步 (Synchronization within the Kernel)

- **7.2.1 Synchronization in Windows**
- **7.2.2 Synchronization in Linux**

### 7.2.1 Windows 的同步 ⭐

#### Kernel 內部

| 環境 | 做法 |
|---|---|
| **Uniprocessor（單處理器）** | 用 **interrupt mask（中斷遮罩）** 保護對全域資源的存取（存取時暫時把可能也會存取該資源的中斷處理程序遮掉） |
| **Multiprocessor（多處理器）** | 用 **spinlock**；而且**持有 spinlock 的 thread 絕不會被搶占**（spinlocking-thread will never be preempted） |

> 💡 補充：為什麼持有 spinlock 不能被搶占？如果它被換下來，其他 CPU 上的 thread 會一直 spin 等一個「根本沒在跑」的 thread 放鎖，白白浪費大量 CPU。

#### Kernel 外部：Dispatcher Objects（分派器物件）

在 kernel 之外，Windows 提供 **dispatcher object**，thread 可以用它來同步。Dispatcher object 可以當作：

| 種類 | 說明 |
|---|---|
| **Mutex** | 互斥鎖 |
| **Semaphore** | 號誌 |
| **Event** | 事件，**行為很像 condition variable**（條件成立時通知等待中的 thread） |
| **Timer** | 計時器，時間到時**通知一個或多個 thread** |

Dispatcher object 有兩種狀態：

| 狀態 | 意義 |
|---|---|
| **Signaled state（已發出信號狀態）** | 物件**可用**，thread 取得它時**不會 block** |
| **Non-signaled state（未發出信號狀態）** | 物件**不可用**，thread 嘗試取得時**會 block** |

> 📌 投影片圖示：**Mutex dispatcher object 的狀態轉換**
> - **nonsignaled → signaled**：**擁有者 thread 釋放 mutex lock**（owner thread releases mutex lock）
> - **signaled → nonsignaled**：**某個 thread 取得 mutex lock**（thread acquires mutex lock）

> 💡 補充：thread 在 non-signaled 的 dispatcher object 上 block 時，狀態會從 ready 變成 waiting，被放進該物件的等待佇列；物件變成 signaled 時，kernel 會把等待的 thread 移回 ready。對 mutex 而言只會喚醒**一個** thread；對 event 則可能喚醒**所有**等待的 thread。Win32 API 用 `WaitForSingleObject()` 等待 dispatcher object。

### 7.2.2 Linux 的同步 ⭐⭐

**Kernel 的可搶占性**：
- **Kernel 2.6 版之前**：用**關閉中斷**來實作短的 critical section（kernel 是 nonpreemptive）。
- **2.6 版以後**：kernel 是 **fully preemptive（完全可搶占）**——task 在 kernel 中執行時也可以被搶占。

**Linux 提供的同步工具**：
- **Semaphores（號誌）**
- **Atomic integers（原子整數）**
- **Spinlocks（自旋鎖）**
- 以上兩者（spinlock 和 semaphore）的 **reader-writer 版本**

**在單 CPU 系統上，spinlock 被「開啟／關閉 kernel preemption」取代**：

| | Single processor（單處理器） | Multiple processors（多處理器） |
|---|---|---|
| 取得 | **Disable kernel preemption**（關閉 kernel 搶占） | **Acquire spin lock**（取得 spinlock） |
| 釋放 | **Enable kernel preemption**（開啟 kernel 搶占） | **Release spin lock**（釋放 spinlock） |

> 💡 補充：為什麼單處理器不用真的 spinlock？第 6 章講過——單處理器上 spin 沒有意義，能放鎖的人拿不到 CPU。只要**不讓別人搶占我**，我做 CS 時就不會有別的 task 進來，效果跟鎖一樣。
> Linux 用每個 task 的 **`preempt_count`** 計數：取得鎖時 +1、釋放時 −1；只要 `preempt_count > 0`（還拿著鎖），kernel 就不會搶占這個 task。
> Linux 的原則：**spinlock（以及開關 kernel 搶占）只在鎖只會被持有很短時間時使用；要持有比較久，就用 semaphore 或 mutex**。

#### Atomic Variables（原子變數）

**`atomic_t`** 是 Linux 的**原子整數**型別。所有用 atomic integer 的數學運算都**不會被打斷**。

📌 投影片例子：
```c
atomic_t counter;
int value;
```

| Atomic Operation（原子操作） | Effect（效果） | 執行後 counter |
|---|---|---|
| `atomic_set(&counter, 5);` | `counter = 5` | 5 |
| `atomic_add(10, &counter);` | `counter = counter + 10` | 15 |
| `atomic_sub(4, &counter);` | `counter = counter - 4` | 11 |
| `atomic_inc(&counter);` | `counter = counter + 1` | 12 |
| `value = atomic_read(&counter);` | `value = 12` | 12 |

> 💡 補充：注意參數順序是 `atomic_add(要加的值, &變數)`，跟直覺相反。atomic integer 適合**計數器**這種單一變數的更新，不需要整個加鎖，所以效率高；但**多個變數一起更新**時還是要用鎖。

---

## 7.3 POSIX 同步 (POSIX Synchronization)

- **Pthreads API** 是給**使用者層（user level）** 的程式設計師用的，**不屬於任何特定的 OS kernel**。
- Pthreads 和 POSIX API 提供 **mutex locks、semaphores、condition variables**。
- 廣泛用於 **UNIX、Linux、macOS**。

> 💡 補充：7.2 講的是 **kernel 開發者**用的工具；7.3、7.4 講的是**一般應用程式設計師**用的工具。

### POSIX Mutex Locks ⭐

**建立並初始化鎖**：
```c
#include <pthread.h>

pthread_mutex_t mutex;

/* create and initialize the mutex lock */
pthread_mutex_init(&mutex, NULL);    // NULL 表示使用預設屬性
```

**取得與釋放鎖**：
```c
/* acquire the mutex lock */
pthread_mutex_lock(&mutex);

/* critical section */

/* release the mutex lock */
pthread_mutex_unlock(&mutex);
```

> 💡 補充：如果鎖已被別人拿走，呼叫 `pthread_mutex_lock()` 的 thread 會 **block** 直到擁有者 unlock。所有 mutex 函式成功時回傳 **0**，失敗回傳錯誤碼。

### POSIX Semaphores ⭐

POSIX 提供兩種版本：

| 版本 | 特性 |
|---|---|
| **Named semaphore（具名號誌）** | 有名字，**不相關的 process**（unrelated processes）可以透過名字共用 |
| **Unnamed semaphore（不具名號誌）** | 沒有名字，**不相關的 process 不能**用（通常給同一個 process 的 threads，或放在共享記憶體裡） |

#### Named Semaphore

```c
#include <semaphore.h>
sem_t *sem;

/* Create the semaphore and initialize it to 1 */
sem = sem_open("SEM", O_CREAT, 0666, 1);
```
- `"SEM"`：semaphore 的**名字**。**其他 process 只要用 `SEM` 這個名字**就能存取同一個 semaphore。
- `O_CREAT`：如果不存在就建立。
- `0666`：存取權限（其他 process 可讀寫）。
- `1`：初始值。

```c
/* acquire the semaphore */
sem_wait(sem);

/* critical section */

/* release the semaphore */
sem_post(sem);
```

#### Unnamed Semaphore

```c
#include <semaphore.h>
sem_t sem;

/* Create the semaphore and initialize it to 1 */
sem_init(&sem, 0, 1);
```
- 第 1 個參數：semaphore 的指標。
- 第 2 個參數 **`0`**：**共享層級**——0 表示只給**同一個 process 的 threads** 共用（非 0 表示放在共享記憶體中給多個 process 用）。
- 第 3 個參數 `1`：初始值。

```c
/* acquire the semaphore */
sem_wait(&sem);

/* critical section */

/* release the semaphore */
sem_post(&sem);
```

> 💡 補充：對照第 6 章——**`sem_wait()` = `wait()` = P**、**`sem_post()` = `signal()` = V**。
> 注意 named 版本的變數本身就是指標（`sem_t *sem`），所以呼叫 `sem_wait(sem)`；unnamed 版本是 `sem_t sem`，要傳位址 `sem_wait(&sem)`。

### POSIX Condition Variables ⭐⭐

POSIX 通常用在 **C/C++**，而**這些語言沒有 monitor**，所以 POSIX condition variable 要**搭配一個 POSIX mutex lock** 來提供互斥。

**建立並初始化**：
```c
pthread_mutex_t mutex;
pthread_cond_t cond_var;

pthread_mutex_init(&mutex, NULL);
pthread_cond_init(&cond_var, NULL);
```

**等待條件 `a == b` 成立的 thread**：
```c
pthread_mutex_lock(&mutex);
while (a != b)
    pthread_cond_wait(&cond_var, &mutex);

pthread_mutex_unlock(&mutex);
```

**通知另一個在 condition variable 上等待的 thread**：
```c
pthread_mutex_lock(&mutex);
a = b;
pthread_cond_signal(&cond_var);
pthread_mutex_unlock(&mutex);
```

**重點** ⭐：
1. **檢查條件前要先鎖 mutex**，因為 `a`、`b` 是共享資料，檢查時不能被改。
2. **`pthread_cond_wait()` 會自動釋放 mutex** 再睡覺，讓其他 thread 有機會拿 mutex 去改條件；被喚醒時會**重新取得 mutex** 才返回。
3. **用 `while` 而不是 `if`**：醒來後要**重新檢查條件**。因為 POSIX 採 **signal-and-continue**（第 6 章），signal 的 thread 繼續執行，被叫醒的 thread 拿回 mutex 時條件可能又被別人改掉了；另外還可能有 **spurious wakeup（虛假喚醒）**。
4. `pthread_cond_signal()` **不會釋放 mutex**，所以 signal 之後要 `pthread_mutex_unlock()`，被叫醒的 thread 才能真的繼續。

> 💡 補充例子：`pthread_cond_wait` 像是**餐廳等候區**——你（thread）拿著號碼牌坐在等候區時，**櫃檯（mutex）會讓給別人用**；叫到你的時候，你要先回到櫃檯（重新拿 mutex）再確認一次「真的有位子了嗎？」（while 重新檢查），因為可能被插隊的人先坐走了。

---

## 7.4 Java 的同步 (Synchronization in Java)

Java 提供豐富的同步功能：
- **Java monitors（Java 監視器）**
- **Reentrant locks（可重入鎖）**
- **Semaphores（號誌）**
- **Condition variables（條件變數）**

### Java Monitors ⭐⭐

- **每個 Java 物件都有一個鎖（a single lock）**。
- 如果方法宣告成 **`synchronized`**，呼叫它的 thread **必須擁有該物件的鎖**。
- 如果鎖被別的 thread 擁有，呼叫的 thread 必須**等鎖被釋放**。
- 擁有者 thread **離開 synchronized 方法時釋放鎖**。

#### 📌 投影片例子：Bounded Buffer（Java 版本）

```java
public class BoundedBuffer<E>
{
    private static final int BUFFER_SIZE = 5;

    private int count, in, out;
    private E[] buffer;

    public BoundedBuffer() {
        count = 0;
        in = 0;
        out = 0;
        buffer = (E[]) new Object[BUFFER_SIZE];
    }

    /* Producers call this method */
    public synchronized void insert(E item) {
        /* See Figure 7.11 */
    }

    /* Consumers call this method */
    public synchronized E remove() {
        /* See Figure 7.11 */
    }
}
```

#### Entry Set（進入集合）與 Wait Set（等待集合）⭐⭐

**Entry set**：thread 嘗試取得**不可用的鎖**時，會被放進物件的 **entry set**。

> 📌 投影片圖示：object lock 有一個 **owner**（擁有者 thread），外面的 thread 排成一列在 **entry set** 等著 **acquire lock**。

**Wait set**：每個物件也有一個 **wait set**。thread 呼叫 **`wait()`** 時：
1. **釋放**該物件的鎖
2. thread 的狀態設為 **blocked**
3. thread 被放進該物件的 **wait set**

> 📌 投影片圖示：object lock 左邊是 **entry set**（等著拿鎖），右邊是 **wait set**（呼叫 wait() 的 thread）。

thread 通常在**等某個條件成立**時呼叫 `wait()`。那它怎麼被通知？

thread 呼叫 **`notify()`** 時：
1. 從 wait set 中選出**任意一個（arbitrary）** thread T
2. 把 T 從 **wait set 移到 entry set**
3. 把 T 的狀態從 **blocked** 改成 **runnable**

T 現在可以**跟其他 thread 競爭鎖**，拿到鎖後再檢查它等待的條件是否成立。

> 💡 補充：**entry set vs. wait set**
> - **Entry set**：「我要進去，但鎖被別人拿著」→ 只要鎖一放開就可以競爭。
> - **Wait set**：「我已經進去過了，但條件不成立，所以我**主動**把鎖交出來」→ 要等別人 `notify()` 才會移回 entry set。
>
> 這和第 6 章 monitor 圖中的 **entry queue** 與 **condition 的等待佇列**是對應的：Java 的每個物件就是一個 monitor，只是**只有一個**（沒有名字的）condition variable。

#### Bounded Buffer 的 `insert()` 與 `remove()`（Figure 7.11）⭐⭐

```java
/* Producers call this method */
public synchronized void insert(E item) {
    while (count == BUFFER_SIZE) {      // buffer 滿了
        try {
            wait();                     // 交出鎖、進 wait set
        }
        catch (InterruptedException ie) { }
    }

    buffer[in] = item;
    in = (in + 1) % BUFFER_SIZE;
    count++;

    notify();                           // 叫醒一個在等的 thread（可能是 consumer）
}
```

```java
/* Consumers call this method */
public synchronized E remove() {
    E item;

    while (count == 0) {                // buffer 空了
        try {
            wait();
        }
        catch (InterruptedException ie) { }
    }

    item = buffer[out];
    out = (out + 1) % BUFFER_SIZE;
    count--;

    notify();                           // 叫醒一個在等的 thread（可能是 producer）

    return item;
}
```

> 💡 補充：
> - 為什麼是 **`while`** 不是 `if`？被 notify 叫醒後，T 只是回到 entry set，**真正拿到鎖時**條件可能又變了（例如另一個 producer 先搶到鎖把空位填滿了），所以要重新檢查。
> - 因為 producer 和 consumer 共用**同一個** wait set，`notify()` 叫醒的「任意一個」thread 可能叫錯人（例如 producer 叫醒了另一個 producer）。實務上常改用 **`notifyAll()`**（叫醒全部，讓它們自己用 while 檢查），或改用下面的 ReentrantLock + 多個 Condition。
> - 對照 7.1.1 的 semaphore 版本：`count` 相當於 `full`，`BUFFER_SIZE - count` 相當於 `empty`，`synchronized` 相當於 `mutex`。

### Java Reentrant Locks（可重入鎖）⭐

- **類似 mutex lock**。
- **`finally` 子句**確保即使 `try` 區塊中發生例外（exception），**鎖仍然會被釋放**。

```java
Lock key = new ReentrantLock();

key.lock();
try {
    /* critical section */
}
finally {
    key.unlock();
}
```

> 💡 補充：
> - **Reentrant（可重入）**：已經擁有鎖的 thread **再次呼叫 `lock()`** 不會把自己鎖死，只會把持有次數 +1；要 `unlock()` 同樣次數才真正釋放。`synchronized` 也是可重入的。
> - 為什麼要放 `finally`？如果 CS 中丟出例外而沒有 unlock，鎖會**永遠不被釋放**，其他 thread 全部卡住（第 6 章「漏掉 signal」的錯誤）。
> - `ReentrantLock` 比 `synchronized` 更有彈性，例如可以設定 **fairness（公平性）**，讓等最久的 thread 先拿到鎖。

### Java Semaphores ⭐

**建構子（Constructor）**：
```java
Semaphore(int value);    // value = 初始值
```

**使用方式**：
```java
Semaphore sem = new Semaphore(1);

try {
    sem.acquire();          // = wait() / P
    /* critical section */
}
catch (InterruptedException ie) { }
finally {
    sem.release();          // = signal() / V
}
```

### Java Condition Variables ⭐

- Condition variable **跟一個 `ReentrantLock` 關聯**。
- 用 `ReentrantLock` 的 **`newCondition()`** 方法建立：
  ```java
  Lock key = new ReentrantLock();
  Condition condVar = key.newCondition();
  ```
- thread 呼叫 **`await()`** 等待，呼叫 **`signal()`** 發出信號。

> 💡 補充：跟 `synchronized` + `wait()`/`notify()` 比，`ReentrantLock` + `Condition` 的好處是**一個鎖可以有多個 condition**（每個有自己的等待佇列），可以**指定要叫醒哪一群 thread**，不會叫錯人。

#### 📌 投影片例子：五個 thread 輪流工作

- 五個 thread，編號 **0..4**。
- 共享變數 **`turn`** 表示**輪到哪個 thread**。
- thread 想工作時呼叫 **`doWork()`**，但**只有輪到它時**才能工作：
  - 不是它的回合 → **等**
  - 是它的回合 → **工作一段時間……**
  - 做完 → **通知下一個輪到的 thread**

必要的資料結構：
```java
Lock lock = new ReentrantLock();
Condition[] condVars = new Condition[5];

for (int i = 0; i < 5; i++)
    condVars[i] = lock.newCondition();     // 每個 thread 一個自己的 condition
```

```java
/* threadNumber is the thread that wishes to do some work */
public void doWork(int threadNumber)
{
    lock.lock();

    try {
        /**
         * If it's not my turn, then wait
         * until I'm signaled.
         */
        if (threadNumber != turn)
            condVars[threadNumber].await();

        /**
         * Do some work for awhile ...
         */

        /**
         * Now signal to the next thread.
         */
        turn = (turn + 1) % 5;
        condVars[turn].signal();
    }
    catch (InterruptedException ie) { }
    finally {
        lock.unlock();
    }
}
```

**怎麼讀**：
- 每個 thread 都在**自己專屬**的 `condVars[threadNumber]` 上等待。
- 做完後把 `turn` 加 1，然後**只叫醒下一個人**（`condVars[turn].signal()`）——這是用 `synchronized` + `notify()` 做不到的精準喚醒。
- `await()` 跟 `pthread_cond_wait()` 一樣，會**自動釋放 `lock`**，被叫醒時再重新取得。

> ⚠️ 留意：投影片（課本）這裡用 `if (threadNumber != turn)`。因為每個 thread 只等自己的 condition，一般情況下沒問題；但 Java 的 `await()` 也可能發生 **spurious wakeup**，實務上建議寫成 `while (threadNumber != turn)` 比較保險。

---

## 7.5 其他做法 (Alternative Approaches)

隨著多核心系統普及，開發多執行緒程式時避免 race condition 和 deadlock 越來越困難。除了鎖以外的三種做法：
1. **Transactional Memory（交易式記憶體）**
2. **OpenMP**
3. **Functional Programming Languages（函數式程式語言）**

### Transactional Memory（交易式記憶體）⭐

📌 考慮一個必須**原子地**執行的函式 `update()`。傳統做法是用 mutex lock：
```c
void update()
{
    acquire();

    /* modify shared data */

    release();
}
```

**Memory transaction（記憶體交易）**：一連串**原子地執行**的記憶體讀寫操作。在程式中加上 **`atomic{S}`**，就能確保 **S 中的敘述原子地執行**：
```c
void update()
{
    atomic {
        /* modify shared data */
    }
}
```

> 💡 補充：
> - 概念來自**資料庫的 transaction**：交易中所有操作都完成就 **commit（提交）**；跟別人衝突就 **abort（中止）並 rollback（回復）**，重新做一次。
> - 好處：
>   1. 由 **transactional memory 系統**（而不是程式設計師）保證原子性。
>   2. **不使用鎖，所以不會 deadlock**。
>   3. 系統能看出哪些操作可以**並行**（例如很多 thread 同時只讀），比整段加鎖更有效率。
> - 可以用**軟體（software transactional memory, STM）** 或**硬體（hardware transactional memory, HTM）** 實作。

### OpenMP ⭐

**OpenMP** 是一組支援**平行程式設計（parallel programming）** 的**編譯器指令（compiler directives）** 與 **API**。

📌 投影片例子：
```c
void update(int value)
{
    #pragma omp critical
    {
        count += value;
    }
}
```

**`#pragma omp critical`** 指令中的程式碼被視為 **critical section**，**原子地執行**（一次只有一個 thread 能進去）。

> 💡 補充：
> - 好處：比直接用 mutex lock **簡單**，程式設計師不用自己管理鎖。
> - 缺點：程式設計師**仍然要自己找出**哪裡可能有 race condition，並自己加上指令；而且因為它本質上像 mutex，**還是可能發生 deadlock**（例如巢狀的 critical section）。
> - OpenMP 在第 4 章 Threads 也出現過（`#pragma omp parallel`）。

### Functional Programming Languages（函數式程式語言）⭐

- 函數式語言提供與 **procedural languages（程序式語言，如 C、C++、Java）** 不同的典範（paradigm）——它們**不維護狀態（state）**。
- **變數是 immutable（不可變的）**：一旦被賦值，就**不能再改變**。
- 因為資料不會被修改，**就不會有 race condition 和 deadlock**。
- **Erlang** 和 **Scala** 等函數式語言因為處理 **data race（資料競爭）** 的方式，越來越受到重視。

> 💡 補充例子：在 C 裡 `count = count + 1` 是**改掉**原本的 `count`；在函數式語言裡，你只能產生一個**新的值**（例如 `newCount = count + 1`），舊的 `count` 不會變。沒有人能改共享資料，自然也就沒有「同時改」的問題。
> Erlang 用 **message passing**（第 3 章）讓各個 process 溝通，不共享記憶體；Scala 是跑在 JVM 上、同時支援函數式與物件導向的語言。

---

## 重點整理

### 三個經典問題的 semaphore 一覽 ⭐⭐⭐

| 問題 | Semaphore／變數 | 初始值 | 用途 |
|---|---|---|---|
| **Bounded buffer** | `mutex` | 1 | 存取 buffer 的互斥 |
| | `empty` | **n** | 空位數 |
| | `full` | **0** | 有資料的格數 |
| **Readers-writers（first）** | `rw_mutex` | 1 | writer 互斥；第一個／最後一個 reader 使用 |
| | `mutex` | 1 | 保護 `read_count` |
| | `read_count` | 0 | 正在讀的 reader 數 |
| **Dining philosophers** | `chopstick[5]` | 全部 1 | 每根筷子一個 semaphore（會死結） |
| （monitor 版） | `state[5]` | THINKING | THINKING／HUNGRY／EATING |
| | `self[5]` | — | 每位哲學家的 condition |

### 一定要會默寫的程式

| 主題 | 關鍵 |
|---|---|
| Producer | `wait(empty); wait(mutex); 放; signal(mutex); signal(full);` |
| Consumer | `wait(full); wait(mutex); 取; signal(mutex); signal(empty);` |
| Reader 進入 | `wait(mutex); read_count++; if (read_count == 1) wait(rw_mutex); signal(mutex);` |
| Reader 離開 | `wait(mutex); read_count--; if (read_count == 0) signal(rw_mutex); signal(mutex);` |
| Writer | `wait(rw_mutex); 寫; signal(rw_mutex);` |
| 哲學家 test(i) | 左右都不是 EATING 且自己 HUNGRY → `state[i] = EATING; self[i].signal();` |

### 真實系統的同步工具 ⭐

| 系統 | 工具 |
|---|---|
| **Windows kernel** | 單處理器：interrupt mask；多處理器：spinlock（持有者不被搶占） |
| **Windows 使用者層** | Dispatcher objects：mutex、semaphore、event、timer；signaled／non-signaled 兩種狀態 |
| **Linux kernel** | 2.6 前關中斷；2.6 後 fully preemptive。semaphore、atomic integer（`atomic_t`）、spinlock、及兩者的 reader-writer 版本；單 CPU 用開關 kernel preemption 取代 spinlock |
| **POSIX／Pthreads** | `pthread_mutex_*`；named（`sem_open`）與 unnamed（`sem_init`）semaphore，`sem_wait`／`sem_post`；`pthread_cond_*` 搭配 mutex |
| **Java** | `synchronized`（monitor，entry set＋wait set，`wait()`／`notify()`）；`ReentrantLock`；`Semaphore`（`acquire`／`release`）；`Condition`（`await`／`signal`） |
| **其他做法** | Transactional memory（`atomic{}`）、OpenMP（`#pragma omp critical`）、函數式語言（immutable） |

### 必背結論

1. Bounded buffer：**先 `wait(empty/full)` 再 `wait(mutex)`**，順序顛倒會 deadlock。
2. Readers-writers：**first = readers 優先 → writer 可能 starvation**；**second = writers 優先 → reader 可能 starvation**。
3. First readers-writers 中，writer 在 CS 時有 n 個 reader 在等：**1 個在 `rw_mutex`、n − 1 個在 `mutex`**。
4. Reader-writer lock：**多個 read mode 可同時持有；write mode 只能一個**。適合 reader 遠多於 writer 的情況。
5. 哲學家 semaphore 解法**會 deadlock**；補救：**最多 4 人上桌**、**兩根都能拿才拿（在 CS 中拿）**、**奇偶不對稱**。
6. 哲學家 monitor 解法：**無 deadlock，但仍可能 starvation**。
7. Linux 單處理器用**關閉 kernel preemption** 取代 spinlock；`atomic_t` 做原子整數運算。
8. POSIX condition variable **要搭配 mutex**（C 沒有 monitor），且等待時用 **`while`** 重新檢查條件。
9. Java 每個物件有**一個鎖**、一個 **entry set**、一個 **wait set**；`wait()` 會**釋放鎖**並進 wait set；`notify()` 把**任意一個** thread 移到 entry set。
10. `ReentrantLock` 的 unlock 要放在 **`finally`**；一個 lock 可以有**多個 `Condition`**。

---

## 容易混淆的觀念對照

| 比較 | A | B |
|---|---|---|
| **`empty` vs. `full`** | 初始 **n**；producer `wait`、consumer `signal` | 初始 **0**；consumer `wait`、producer `signal` |
| **`mutex` vs. `rw_mutex`（readers-writers）** | 保護 **`read_count`** 這個計數器 | 保護**資料庫本身**；writer 與第一／最後一個 reader 使用 |
| **First vs. Second readers-writers** | **Readers** 優先，writer 可能餓死 | **Writers** 優先，reader 可能餓死 |
| **Deadlock vs. Starvation（哲學家）** | 五人各拿一根筷子，**全部卡住** | 系統有在動，但**某一位**一直吃不到 |
| **Semaphore 解法 vs. Monitor 解法（哲學家）** | 一根一根拿，**可能 deadlock** | 兩根都能拿才拿，**無 deadlock**、仍可能 starvation |
| **Signaled vs. Non-signaled（Windows）** | 物件**可用**，取得時不會 block | 物件**不可用**，取得時會 block |
| **Named vs. Unnamed semaphore（POSIX）** | `sem_open("SEM", ...)`；**不相關的 process** 可用名字共用 | `sem_init(&sem, 0, 1)`；不相關的 process 不能用 |
| **`sem_wait`／`sem_post` vs. `wait`／`signal`** | POSIX 的名稱 | 課本（第 6 章）的名稱；同樣是 P／V |
| **Entry set vs. Wait set（Java）** | 等著**拿鎖**的 thread | 呼叫了 `wait()`、**交出鎖**等條件的 thread |
| **`notify()` vs. `notifyAll()`（💡 補充）** | 叫醒 wait set 中**任意一個** | 叫醒 wait set 中**全部** |
| **`synchronized` vs. `ReentrantLock`** | 語言內建，每個物件一個鎖、一個隱含的 condition | 類別，需手動 `lock`／`unlock`（放 finally）；可有**多個 Condition** |
| **`wait()`／`notify()` vs. `await()`／`signal()`（Java）** | 搭配 `synchronized` | 搭配 `ReentrantLock` 的 `Condition` |
| **Transactional memory vs. OpenMP critical** | `atomic{}`，由系統保證原子性，**不用鎖、不會 deadlock** | `#pragma omp critical`，本質像 mutex，**仍可能 deadlock** |

---

## 作業（Homework）

> 本章投影片沒有附作業。第 6 章的作業（Homework 2 擇 1）中，「**至 YouTube 尋找與 Ch6 & Ch7 課程相關的影片**」這一題的範圍**包含本章**，可以參考第 6 章筆記的「作業」一節。

> 💡 可以拿來找影片或自我練習的主題：bounded buffer 的 semaphore 順序為什麼不能顛倒、readers-writers 第 4 步（if 在 mutex 外）為什麼錯、哲學家問題的 deadlock 與三種補救、Java 的 entry set／wait set、`pthread_cond_wait` 為什麼要用 while。

---

## 英中詞彙總表

### A–D

| English | 中文 | 補充 |
|---|---|---|
| abort | 中止 | transaction 衝突時 |
| arbitrary | 任意的 | notify() 選任意一個 thread |
| asymmetric solution | 不對稱解法 | 奇偶哲學家拿筷子順序不同 |
| atomic integer | 原子整數 | Linux 的 atomic_t |
| atomic_t | 原子整數型別 | Linux kernel |
| atomic{S} | 原子區塊 | transactional memory |
| blocked | 阻塞的 | |
| bounded-buffer problem | 有界緩衝區問題 | producer-consumer |
| chopstick | 筷子 | 每根一個 semaphore |
| classical problem | 經典問題 | |
| commit | 提交 | transaction 成功 |
| compiler directive | 編譯器指令 | OpenMP 的 #pragma |
| concurrency-control problem | 並行控制問題 | |
| condition variable | 條件變數 | |
| consumer | 消費者 | |
| critical section | 臨界區 | |
| data race | 資料競爭 | |
| database | 資料庫 | readers-writers 的共享資料 |
| deadlock | 死結 | |
| deadlock-free | 無死結的 | |
| dining-philosophers problem | 哲學家用餐問題 | |
| dispatcher object | 分派器物件 | Windows |

### E–N

| English | 中文 | 補充 |
|---|---|---|
| eating | 吃飯 | 哲學家狀態 EATING |
| empty | 空的 | 空位數 semaphore，初始 n |
| entry function | 進入函式 | 給外部呼叫的 monitor 函式 |
| entry set | 進入集合 | Java：等著拿鎖的 thread |
| Erlang | Erlang 語言 | 函數式語言 |
| event | 事件 | Windows dispatcher object，類似 condition variable |
| exclusive access | 獨佔存取 | writer 需要 |
| finally clause | finally 子句 | 確保 unlock |
| first readers-writers problem | 第一讀者寫者問題 | readers 優先 |
| full | 滿的 | 有資料格數 semaphore，初始 0 |
| fully preemptive | 完全可搶占 | Linux 2.6 以後 |
| functional programming language | 函數式程式語言 | |
| hungry | 飢餓（肚子餓） | 哲學家狀態 HUNGRY |
| immutable | 不可變的 | 函數式語言的變數 |
| interrupt mask | 中斷遮罩 | Windows 單處理器 |
| kernel preemption | 核心搶占 | |
| lock | 鎖 | |
| memory transaction | 記憶體交易 | |
| monitor | 監視器 | |
| mutex lock | 互斥鎖 | |
| named semaphore | 具名號誌 | sem_open |
| newCondition() | 建立條件變數 | ReentrantLock 的方法 |
| non-signaled state | 未發出信號狀態 | 不可用，會 block |
| notify() | 通知 | Java |

### O–R

| English | 中文 | 補充 |
|---|---|---|
| OpenMP | OpenMP | 平行程式設計指令與 API |
| owner | 擁有者 | 持有鎖的 thread |
| parallel programming | 平行程式設計 | |
| philosopher | 哲學家 | |
| POSIX | 可攜式作業系統介面 | Portable Operating System Interface |
| procedural language | 程序式語言 | C、Java |
| producer | 生產者 | |
| pthread_cond_signal() | 發出條件信號 | POSIX |
| pthread_cond_wait() | 等待條件 | 自動釋放 mutex |
| pthread_mutex_lock() | 取得互斥鎖 | POSIX |
| pthread_mutex_unlock() | 釋放互斥鎖 | POSIX |
| Pthreads | POSIX 執行緒 | |
| read_count | 讀者計數 | 正在讀的 reader 數 |
| reader | 讀者 | 只讀 |
| reader-writer lock | 讀寫鎖 | read mode／write mode |
| readers-writers problem | 讀者寫者問題 | |
| reentrant lock | 可重入鎖 | Java ReentrantLock |
| remedy | 補救、糾正 | |
| rollback | 回復 | |
| runnable | 可執行的 | Java thread 狀態 |
| rw_mutex | 讀寫互斥號誌 | 舊版叫 wrt、rw_wrt |

### S–Z

| English | 中文 | 補充 |
|---|---|---|
| Scala | Scala 語言 | 函數式＋物件導向 |
| second readers-writers problem | 第二讀者寫者問題 | writers 優先 |
| sem_init() | 初始化號誌 | unnamed semaphore |
| sem_open() | 開啟號誌 | named semaphore |
| sem_post() | 釋放號誌 | = signal() |
| sem_wait() | 等待號誌 | = wait() |
| semaphore | 號誌 | |
| shared database | 共享資料庫 | |
| signaled state | 已發出信號狀態 | 可用 |
| spinlock | 自旋鎖 | |
| spurious wakeup | 虛假喚醒 | 所以要用 while |
| starvation | 飢餓 | |
| starvation-free | 無飢餓的 | |
| synchronization primitive | 同步基本元件 | |
| synchronized | 同步的 | Java 關鍵字 |
| thinking | 思考 | 哲學家狀態 THINKING |
| timer | 計時器 | Windows dispatcher object |
| transactional memory | 交易式記憶體 | |
| unnamed semaphore | 不具名號誌 | sem_init |
| wait set | 等待集合 | Java：呼叫 wait() 的 thread |
| wait() | 等待 | Java：釋放鎖進 wait set |
| writer | 寫者 | 會修改資料 |
