# 作業系統 Chapter 6：Synchronization Tools（同步工具）筆記

> **教材**：*Operating System Concepts*, 10th ed.（Silberschatz, Galvin, Gagne）
> **投影片**：Mei-Ling Chiang 教授，暨南大學資管系（2026/11/17，共 126 頁）
> **筆記說明**：
> - 英文專有名詞第一次出現時以「**English（中文）**」標示，文末有完整詞彙表。
> - 標示「📌 投影片例子」者出自投影片；標示「💡 補充例子」或「💡 補充」者是為了幫助理解另外加的比喻或說明，不在投影片內。
> - 標示「⚠️」者是投影片中疑似筆誤或需要留意的地方。
> - 投影片的虛擬碼中，`wait(S)` 的條件在 PDF 文字裡顯示為 `while (S  0)`，那是 **`S <= 0`**（≤ 符號沒被抽出來），本筆記一律寫成 `S <= 0`。
> - CS 是 **critical section（臨界區）** 的縮寫。

---

## 目錄

- [0. 本章要回答的問題](#0-本章要回答的問題)
- [開場：為什麼需要同步](#開場為什麼需要同步)
- [6.1 背景](#61-背景-background)
- [6.2 臨界區問題](#62-臨界區問題-the-critical-section-problem)
- [6.3 Peterson's Solution](#63-petersons-solution)
- [6.4 硬體對同步的支援](#64-硬體對同步的支援-hardware-support-for-synchronization)
- [6.5 Mutex Locks](#65-mutex-locks互斥鎖)
- [6.6 Semaphores](#66-semaphores號誌)
- [6.7 Monitors](#67-monitors監視器)
- [6.8 Liveness](#68-liveness活性)
- [6.9–6.10 Evaluation 與 Summary](#69610-evaluation-與-summary)
- [重點整理](#重點整理)
- [容易混淆的觀念對照](#容易混淆的觀念對照)
- [作業（Homework）](#作業homework)
- [英中詞彙總表](#英中詞彙總表)

---

## 0. 本章要回答的問題

| 問題 | 中文 | 對應章節 |
|---|---|---|
| Why do cooperating processes need synchronization? | 合作的 process 為什麼需要同步？ | 6.1 |
| What is a **race condition** and the **critical-section problem**? | 什麼是**競爭情況**與**臨界區問題**？ | 6.1–6.2 |
| How can software alone solve it? | 只靠軟體怎麼解？ | 6.3 Peterson's solution |
| What does hardware provide? | 硬體提供了什麼幫助？ | 6.4 |
| What higher-level tools does the OS provide? | OS 提供哪些較高階的工具？ | 6.5 mutex、6.6 semaphore、6.7 monitor |
| What can still go wrong? | 用了工具還會出什麼問題？ | 6.8 deadlock、priority inversion |

**本章目標（Chapter Objectives）**：
- 描述 **critical-section problem（臨界區問題）**，並舉例說明 **race condition（競爭情況）**。
- 說明解決臨界區問題的**硬體方法**：**memory barriers（記憶體屏障）**、**compare-and-swap（比較並交換）** 指令、**atomic variables（原子變數）**。
- 示範如何用 **mutex locks（互斥鎖）**、**semaphores（號誌）**、**monitors（監視器）** 與 **condition variables（條件變數）** 解決臨界區問題。
- 評估這些工具在 **low-、moderate-、high-contention（低／中／高度競爭）** 情境下的表現。

**本章大綱**：6.1 Background → 6.2 The Critical-Section Problem → 6.3 Peterson's Solution → 6.4 Hardware Support for Synchronization → 6.5 Mutex Locks → 6.6 Semaphores → 6.7 Monitors → 6.8 Liveness → 6.9 Evaluation → 6.10 Summary

> 💡 補充：一句話抓住本章——**多個執行單位同時改同一份資料，結果會跟「誰先誰後」有關；同步工具的工作就是讓「改資料」這段程式一次只有一個人在做。** 本章的工具由低階到高階：硬體指令 → mutex lock → semaphore → monitor。

---

## 開場：為什麼需要同步

### 從並行執行說起

📌 投影片前幾頁用圖帶出背景：

| 概念 | 說明 |
|---|---|
| **CPU scheduling（CPU 排程）** | 單一 CPU 輪流執行 process 1、2、3、4（第 5 章） |
| **Concurrent execution（並行執行）** | 多個 process 同時存在於記憶體中，**交錯（interleave）**使用 CPU；**time-sharing systems（分時系統）**中，任務沿著時間軸輪流執行 |
| **Parallel execution（平行執行）** | 有多個 CPU，不同 process 真的**同時**在不同 CPU 上跑 |

不論是 concurrent 還是 parallel，只要有**共享資料**，就可能出問題。

### Independent vs. Cooperating Processes

| 種類 | 中文 | 說明 |
|---|---|---|
| **Independent process** | 獨立的 process | 不會影響別人，也不被別人影響（不共享資料） |
| **Cooperating process** | 合作的 process | 會影響別人或被別人影響，通常因為**共享資料** |

> 📌 投影片例子：**十字路口「馬路如虎口」**
> 四個方向的車都要通過路口中間那塊區域，那塊區域就是 **critical section**（投影片標註「緊要的，關鍵性的，危急的」）。如果兩台車同時開進去，就會撞車。路口一次只能讓一個方向的車通過。

> 📌 投影片例子：**平交道（鐵路柵欄）與舉旗的號誌員**
> 火車要通過時柵欄放下、紅燈亮起，汽車和行人必須等待；火車通過後柵欄升起才能走。這正是 **semaphore（號誌）** 這個名字的由來——鐵路上用旗子或燈號控制誰能進入共用的軌道區段。

> 📌 投影片例子：**搶頭香與抽號碼牌**
> 廟裡搶頭香時大家一窩蜂衝進去（沒有秩序，誰搶到算誰的）；銀行或郵局則是**抽號碼牌**，照號碼依序服務，每個人等待的時間有上限。
>
> 💡 補充：這兩張圖剛好對應到後面兩種做法——
> - 搶頭香 ≈ 單純用 `test_and_set()`／`compare_and_swap()` 的鎖：大家搶，**可能有人一直搶不到**（不滿足 bounded waiting）。
> - 抽號碼牌 ≈ 有排隊順序的做法（如 [6.4.2 的 bounded-waiting 版本](#bounded-waiting-mutual-exclusion-with-compare_and_swap-)、FIFO 的 semaphore waiting queue）：保證**等待有上限**。

### 📌 投影片例子：銀行存提款

銀行帳戶 `Saving = 100`，存款和提款**同時**進行：

| 存款（Deposit） | 提款（Withdraw） |
|---|---|
| `Money = Saving`（讀到 100） | `Money = Saving`（讀到 100） |
| `Money += 50`（變成 150） | `Money -= 50`（變成 50） |
| 把 `Money` 寫回 `Saving` | 把 `Money` 寫回 `Saving` |

正確結果應該是 100 + 50 − 50 = **100**。
但兩邊都先讀到 100，最後誰**後寫回**，帳戶就是誰的值：
- 存款後寫 → `Saving = 150`（銀行虧錢）
- 提款後寫 → `Saving = 50`（客戶虧錢）

> **Concurrently access to shared data. Data is incorrect when operations are not atomic!!!**
> 並行存取共享資料時，如果操作不是**原子的（atomic）**，資料就會錯。

**Atomic（原子的）**：一個操作要嘛**整個做完**，要嘛**完全沒做**，中間不會被打斷、也不會被別人看到「做一半」的狀態。

---

## 6.1 背景 (Background)

### Cooperating process 如何共享資料

**Cooperating process** 會影響系統中其他正在執行的 process，或被它們影響。共享資料的方式有兩種：
1. **直接共享 logical address space（邏輯位址空間）**（程式碼和資料都共享）——透過 **threads（執行緒）**。
2. 只透過 **shared memory（共享記憶體）** 或 **message passing（訊息傳遞）** 共享資料（第 3 章的 IPC）。

**並行存取共享資料可能造成 data inconsistency（資料不一致）**，所以需要機制來確保共享 logical address space 的 cooperating process **有秩序地執行（orderly execution）**。

> 📌 投影片複習：cooperating process 的並行執行需要兩種機制：
> - 讓 process 互相**溝通（communicate）**的機制 → **第 3 章**（IPC）
> - 讓 process **同步（synchronize）**動作的機制 → **第 6 章**（本章）

### Producer-Consumer Problem（生產者－消費者問題）

**Producer（生產者）** process 產生資訊，給 **consumer（消費者）** process 消耗。這是 cooperating process 的典型範例（**paradigm**）。

中間的 **buffer（緩衝區）** 可以：
- 由 **OS** 透過 IPC 機制提供，或
- 由應用程式設計師用 **shared memory** 自己寫。

#### 第 3 章的解法：Bounded-Buffer Shared-Memory Solution（有界緩衝區）

共享資料：
```c
#define BUFFER_SIZE 10
typedef struct {
    ...
} item;
item buffer[BUFFER_SIZE];
int in = 0;    // 下一個空位（next free position）
int out = 0;   // 第一個有資料的位置（first full position）
```

- **Buffer 空（empty）**：`in == out`
- **Buffer 滿（full）**：`((in + 1) % BUFFER_SIZE) == out`

```c
/* Producer */                                /* Consumer */
item nextProduced;                            item nextConsumed;
while (true) {                                while (true) {
    /* produce an item in nextProduced */         while (in == out)            // empty
    while (((in + 1) % BUFFER_SIZE) == out)           ; /* do nothing */
        ; /* do nothing */  // full               nextConsumed = buffer[out];
    buffer[in] = nextProduced;                    out = (out + 1) % BUFFER_SIZE;
    in = (in + 1) % BUFFER_SIZE;                  /* consume the item in nextConsumed */
}                                             }
```

**缺點**：這個解法同時**最多只能放 `BUFFER_SIZE − 1` 個 item**（要空一格來區分「空」和「滿」）。

> 💡 補充例子：`BUFFER_SIZE = 10`，如果放滿 10 個，`in` 會繞一圈回到等於 `out`，這時 `in == out` 就分不出是「全空」還是「全滿」。所以故意少放一個。

#### 改良版：加一個共享的 `counter`

為了能放滿 `BUFFER_SIZE` 個 item，加一個整數 **`counter`**：初始為 0，放入一個 item 就 `+1`，取出一個就 `−1`。

```c
/* Producer */                                /* Consumer */
while (true) {                                while (true) {
    /* produce an item in nextProduced */         while (counter == 0)
    while (counter == BUFFER_SIZE)                    ; /* do nothing */
        ; /* do nothing */                        nextConsumed = buffer[out];
    buffer[in] = nextProduced;                    out = (out + 1) % BUFFER_SIZE;
    in = (in + 1) % BUFFER_SIZE;                  counter--;
    counter++;                                    /* consume the item in nextConsumed */
}                                             }
```

> ⚠️ 投影片第 28 頁 consumer 最後一行註解寫成 `/* produce an item in nextProduced */`，應該是 `/* consume the item in nextConsumed */`。

### Incorrect State：`counter++` 和 `counter--` 不是原子的

兩段程式**各自單獨執行都正確**，但**並行執行時可能出錯**。原因是 `counter++` 在機器語言裡其實是三個步驟：

| `counter++` | `counter--` |
|---|---|
| `register1 = counter` | `register2 = counter` |
| `register1 = register1 + 1` | `register2 = register2 - 1` |
| `counter = register1` | `counter = register2` |

> 📌 投影片例子：組合語言版本
> ```
> counter = counter + 1
>   LDA counter    ; 把記憶體中的 counter 載入 A 暫存器（Load）
>   ADD #1         ; A = A + 1
>   STA counter    ; 把 A 存回記憶體（Store）
> ```
> CPU 的算術運算（ADD、SUB、MUL、DIV）只能在**暫存器（register）**裡做，所以一定要「讀 → 算 → 寫回」三步。
>
> ⚠️ 投影片第 30 頁最後一行寫 `STA count`，應為 `STA counter`。

#### 📌 投影片例子：`counter = 5`，producer 和 consumer 各執行一次

正確答案應該是 **5**（+1 再 −1）。

**交錯情況一**：

| 時間 | 執行者 | 動作 | 結果 |
|---|---|---|---|
| T0 | producer | `register1 = counter` | register1 = 5 |
| T1 | producer | `register1 = register1 + 1` | register1 = 6 |
| T2 | consumer | `register2 = counter` | register2 = 5 |
| T3 | consumer | `register2 = register2 - 1` | register2 = 4 |
| T4 | producer | `counter = register1` | counter = 6 |
| T5 | consumer | `counter = register2` | **counter = 4**（錯） |

**交錯情況二**（T4、T5 對調）：

| 時間 | 執行者 | 動作 | 結果 |
|---|---|---|---|
| T0–T3 | 同上 | | register1 = 6、register2 = 4 |
| T4 | consumer | `counter = register2` | counter = 4 |
| T5 | producer | `counter = register1` | **counter = 6**（錯） |

兩種都是 **incorrect state（不正確的狀態）**。只有當其中一方的三個步驟**完整做完**，另一方才開始，答案才會是 5。

> 💡 補充例子：如果在多執行緒程式裡讓兩個 thread 各自做 100 萬次 `counter++`，最後的值幾乎一定**小於** 200 萬，而且每次執行結果都不同——這就是 race condition 最經典的實驗。

### Race Condition（競爭情況）⭐

> **定義**：多個 process **並行地存取並修改同一份資料**，而執行結果**取決於存取發生的特定順序**，這種情況稱為 **race condition**。

**防止 race condition 的方法**：
- 確保**同一時間只有一個 process** 能操作共享資料（例如 `counter`）。
- 也就是需要在 cooperating process 之間做 **process synchronization（行程同步）** 與 **coordination（協調）**。

---

## 6.2 臨界區問題 (The Critical-Section Problem)

### 定義

- 系統中有 n 個 process {P0, P1, …, Pn−1}。
- 每個 process 都有一段程式碼稱為 **critical section（臨界區）**，在這段程式中 process 可能會**存取並更新**與至少一個其他 process **共享的資料**。
- **問題**：確保當一個 process 在執行它的 critical section 時，**沒有其他 process 可以執行它們的 critical section**。
  - 也就是：**不會有兩個 process 同時在各自的 critical section 中**。

**Critical-section problem** 就是要設計一個 **protocol（協定）**，讓 process 可以用它來同步彼此的動作，以合作的方式共享資料。critical section 的執行必須是 **mutually exclusive（互斥的）**。

> 📌 投影片例子（十字路口動畫）：當一台車正在路口中間（在它的 critical section）時，其他方向的車都不能進入路口（不能進入它們的 critical section）。

### 一個 process 的典型結構 ⭐

```c
do {
    entry section        // 請求進入 critical section 的程式碼
        critical section
    exit section         // 離開 critical section 後執行的程式碼
        remainder section  // 其餘的程式碼
} while (true);
```

| 區段 | 中文 | 作用 |
|---|---|---|
| **entry section** | 進入區 | **請求許可**進入 critical section |
| **critical section** | 臨界區 | 存取共享資料 |
| **exit section** | 離開區 | 告訴別人「我出來了」 |
| **remainder section** | 剩餘區 | 跟共享資料無關的程式 |

> 💡 補充例子：把它想成**公共廁所**——敲門／看門鎖（entry section）→ 上廁所（critical section）→ 開鎖出來（exit section）→ 回去做自己的事（remainder section）。

### 解法必須滿足的三個條件 ⭐⭐

| 條件 | 中文 | 意思 |
|---|---|---|
| **Mutual Exclusion** | 互斥 | 如果 Pi 在它的 CS 中執行，其他 process **都不能**在它們的 CS 中執行。 |
| **Progress** | 進行、進展 | 如果沒有 process 在 CS 中，而有些 process 想進入，那**最終一定會有一個被選中進入**；而且這個選擇**不能被不想進入的 process 擋住**（只有不在 remainder section 的 process 能參與決定），也不能無限延後。 |
| **Bounded Waiting** | 有限等待 | 從某個 process 提出進入 CS 的請求，到它真的被允許進入之間，**其他 process 能進入 CS 的次數有上限（bound / limit）**。 |

另外還有一個前提：**不能對 n 個 process 的相對執行速度做任何假設（No assumption concerning relative speed）**。

> 💡 補充例子：用公共廁所來記
> - **Mutual exclusion**：一間廁所一次只能一個人。
> - **Progress**：廁所沒人而有人在排隊，就應該讓人進去；不能因為「某個根本不想上廁所的人」沒有按鈕而讓大家都進不去。
> - **Bounded waiting**：你排隊後，別人插隊的次數有上限，不會永遠輪不到你。

> 💡 補充：**Progress 和 bounded waiting 的差別**
> - Progress 是「**整體**有沒有在前進」——有空位、有人要進，就不能卡住。
> - Bounded waiting 是「**某一個人**會不會一直等」——即使整體一直有人進進出出（有 progress），也要保證特定 process 不會 starvation。

### Kernel 裡的 Race Condition

在任何時間點，OS 中可能有很多 **kernel-mode process（核心模式的 process）** 同時活躍，kernel 程式碼本身就會有 race condition，例如存取：
- **open file list（開啟檔案列表）**
- 維護 **memory allocation（記憶體配置）** 的資料結構
- **process lists（行程列表）**
- **interrupt handling（中斷處理）**

**由 kernel 開發者負責確保 OS 沒有這些 race condition。**

> 📌 投影片例子：**fork() 與 `next_available_pid`**
> P0 和 P1 同時呼叫 `fork()` 建立 child process。kernel 變數 `next_available_pid` 表示下一個可用的 **pid（process identifier）**。
> 如果沒有互斥，兩個 process 可能**同時讀到同一個值**（例如 2615），於是**同一個 pid 被分配給兩個不同的 process**！

### OS 處理 critical section 的兩種方式

| 方式 | 中文 | 說明 | race condition？ |
|---|---|---|---|
| **Preemptive kernel** | 可搶占式核心 | 允許 process 在 **kernel mode** 執行時被搶占 | **可能有**，必須小心設計，確保共享的 kernel 資料沒有 race condition |
| **Nonpreemptive kernel** | 不可搶占式核心 | 在 kernel mode 執行的 process **不會被搶占**，會一直執行到離開 kernel mode、block，或自願讓出 CPU | **基本上沒有**（對 kernel 資料結構而言），因為同一時間 kernel 中只有一個 process 活躍 |

> 📌 投影片例子：多個 CPU 共用一個 **shared run queue（共享的就緒佇列）** 會有 race condition，要用 lock 機制：
> ```
> lock
> dequeue / enqueue
> unlock
> ```
>
> ⚠️ 留意：nonpreemptive kernel「沒有 race condition」只對**單處理器**成立。在 **SMP（多處理器）**上，不同 CPU 可以同時在 kernel mode 執行，仍然要加鎖。

#### 為什麼有人偏好 preemptive kernel？⭐

1. **反應比較快（more responsive）**：kernel-mode process 不太可能霸佔 CPU 太久，讓其他等待的 process 一直等。
2. **比較適合 real-time programming（即時程式設計）**：可以讓 real-time process 搶占正在 kernel 中執行的 process。

---

## 6.3 Peterson's Solution

### 基本設定

**Peterson's solution** 是一個經典的**純軟體（software-based）**臨界區解法。
- 只適用於**兩個 process**（P0 和 P1），它們**輪流（alternate）**在 critical section 和 remainder section 之間執行。
- 寫 Pi 的程式時，用 **Pj** 代表另一個 process（j = 1 − i）。

兩個 process 共享兩個變數：
```c
int turn;          // 輪到誰進入 critical section
boolean flag[2];   // flag[i] = true 表示 Pi 已經準備好（想要）進入 critical section
```
初始值：`flag[0] = flag[1] = false`；`turn` 為 0 或 1。

### 演算法 ⭐⭐

```c
while (true) {
    flag[i] = true;              // 我想進去
    turn = j;                    // 但先讓你（禮讓）
    while (flag[j] && turn == j)
        ;                        // 你也想進、而且輪到你 → 我等
        /* critical section */
    flag[i] = false;             // 我出來了
        /* remainder section */
}
```

兩個 process 展開寫：

| Process P0 | Process P1 |
|---|---|
| `flag[0] = TRUE;` | `flag[1] = TRUE;` |
| `turn = 1;` | `turn = 0;` |
| `while (flag[1] && turn == 1) ;` | `while (flag[0] && turn == 0) ;` |
| `// critical section` | `// critical section` |
| `flag[0] = FALSE;` | `flag[1] = FALSE;` |
| `// remainder section` | `// remainder section` |

> ⚠️ 投影片第 50 頁 P1 的條件寫成 `while (flag[0]) && (turn==0)`，括號位置錯誤，應為 `while (flag[0] && turn == 0)`。

> 💡 補充例子：**兩個人在門口互相禮讓**
> 兩個人同時走到一扇只能過一人的門：兩人都先舉手說「我要過」（`flag[i] = true`），再說「你先請」（`turn = j`）。
> 兩人幾乎同時說「你先請」時，**最後說的那句會蓋掉前一句**——最後說「你先請」的人就是那個要等的人，另一個人先過。

**All three requirements are met!!!** Peterson's solution 滿足互斥、progress、bounded waiting 三個條件（在理想的記憶體模型下）。

> 📌 投影片圖示：在**多處理器**上，P0 和 P1 分別在不同 CPU 上執行，共享的 `turn`、`flag[0]`、`flag[1]` 放在 RAM 中。

### 證明 1：Mutual Exclusion

Pi 進入 CS **只有在** `flag[j] == false` **或** `turn == i` 時。

- 如果 P0（或 P1）已經在 CS 中，P1（或 P0）想進入：雖然 `flag[0] = flag[1] = TRUE`，但 `turn = 0`（或 `turn = 1`），所以後來的那個**必須等**。
- 如果 P0 和 P1 **同時**想進入（`flag[0] = flag[1] = TRUE`）：`turn` 只能是 0 或 1 其中一個值 → `turn = 0` 則 P1 在迴圈中等，`turn = 1` 則 P0 在迴圈中等。

| flag[0] | flag[1] | turn | P0 | P1 |
|---|---|---|---|---|
| 1 | 1 | 0 | **in CS** | in looping（等待） |
| 1 | 1 | 1 | in looping（等待） | **in CS** |

關鍵：**`turn` 這個變數同一時間只能有一個值**，所以不可能兩個都通過 while。

### 證明 2：Progress

Pi 只有在 `flag[j] == true` **且** `turn == j` 時才會卡在 while 迴圈。
- 如果 Pj **沒有要進入 CS**，`flag[j] = false`，Pi 就可以進入 → 不想進的人擋不住想進的人。
- 如果兩個都想進，由 `turn` 決定誰進。
  - 例如 `turn == i`：Pi 進入 CS、Pj 在迴圈中；Pi 離開 CS 時設 `flag[i] = false`，Pj 就可以進入。

| flag[0] | flag[1] | turn | P0 | P1 |
|---|---|---|---|---|
| 0 | 1 | — | out CS | **in CS** |
| 1 | 0 | — | **in CS** | out CS |
| 1 | 1 | 0 | **in CS** | in looping |
| 1 | 1 | 1 | in looping | **in CS** |

### 證明 3：Bounded Waiting

如果 Pi 在 while 迴圈中等待，而 Pj 離開 CS 後**又想再進來**，Pj 會重新設 `flag[j] = true` 和 **`turn = i`**——這就把機會讓給了 Pi。
所以 Pi **最多等 Pj 進入一次**就一定能進入 CS（bound = 1）。

> 📌 投影片圖示：P0 在 while 中等待時，P1 在 CS 中；P1 出來設 `flag[1] = False`；P1 若想再進來，必須先 `flag[1] = True; turn = 0;`，此時 P0 的條件 `turn == 1` 不成立，P0 進入。

### 📌 投影片問題：如果把 `turn = j` 改成 `turn = i` 呢？

| 原本（正確） | 改成 |
|---|---|
| `flag[i] = true;` | `flag[i] = true;` |
| `turn = j;` | `turn = i;` |
| `while (flag[j] && turn == j);` | `while (flag[j] && turn == j);` |

> 💡 補充分析（投影片只提出問題）：改成 `turn = i` 後，每個人都「說輪到自己」，**最後寫 `turn` 的人反而不用等**，於是**互斥會被破壞**：
>
> | 步驟 | 動作 | 結果 |
> |---|---|---|
> | 1 | P0：`flag[0] = true; turn = 0;` | |
> | 2 | P0：檢查 `flag[1] && turn == 1` → `flag[1]` 是 false | **P0 進入 CS** |
> | 3 | P1：`flag[1] = true; turn = 1;` | |
> | 4 | P1：檢查 `flag[0] && turn == 0` → `turn` 是 1 | **P1 也進入 CS**（錯） |
>
> 原本的 `turn = j` 是「**禮讓**」，最後禮讓的人等；改成 `turn = i` 是「**搶**」，結果 P1 自己把 `turn` 改掉就讓自己的等待條件不成立。

### Peterson's Solution 在現代架構上不保證正確 ⭐

Peterson's solution 拿來**示範演算法**很好，但在**現代電腦架構上不保證能正確運作**。理解它為什麼失敗，也能幫助更了解 race condition。

**原因**：為了提升效能，**processor（處理器）和／或 compiler（編譯器）可能會重新排列（reorder）沒有相依性的操作**。
- 對**單執行緒**程式沒問題，結果永遠一樣。
- 對**多執行緒**程式，reorder 可能產生**不一致或意料之外的結果**！

#### 📌 投影片例子：flag 與 x

兩個 thread 共享：
```c
boolean flag = false;
int x = 0;
```

| Thread 1 | Thread 2 |
|---|---|
| `while (!flag) ;` | `x = 100;` |
| `print x` | `flag = true;` |

- **預期輸出**：100。
- 但 Thread 2 的兩行**沒有相依性**，可能被 reorder 成：
  ```c
  flag = true;
  x = 100;
  ```
- 這樣 Thread 1 可能在 `x = 100` 執行前就看到 `flag == true`，**輸出 0**！

#### 📌 投影片例子：Peterson's solution 被 reorder 的後果

如果 P0、P1 的 `flag[i] = TRUE` 和 `turn = j` **被對調**（先寫 turn 再寫 flag），可能發生：

| 順序 | 執行者 | 動作 | 結果 |
|---|---|---|---|
| 1 | P0 | `turn = 1` | |
| 2 | P1 | `turn = 0` | turn = 0 |
| 3 | P1 | `flag[1] = TRUE` | |
| 4 | P1 | 檢查 `flag[0] && turn == 0` → `flag[0]` 還是 false | |
| 5 | P1 | | **P1 進入 CS** |
| 6 | P0 | `flag[0] = TRUE` | |
| 7 | P0 | 檢查 `flag[1] && turn == 1` → `turn` 是 0 | |
| 8 | P0 | | **P0 也進入 CS**（錯） |

> **This allows both processes to be in their critical section at the same time!**

> 📌 投影片補充說明：Peterson's solution 是用軟體解 critical section problem。由於現代電腦架構執行 load、store 等基本機器指令的方式，**不保證 Peterson's solution 能在這些架構上正確運作**。在 **multicore multiprocessors** 下，CPU 可能 reorder memory access，要加 **memory barrier**（處理器指令，又稱 **memory fences / mfence**）才能確保 memory access 的順序不被 CPU reorder。
> 投影片附的延伸閱讀：Bartosz Milewski〈Who ordered memory fences on an x86?〉、〈Multicores and Publication Safety〉。

---

## 6.4 硬體對同步的支援 (Hardware Support for Synchronization)

很多系統提供**硬體支援**來實作 critical section 的程式碼。

**最簡單的想法：Uniprocessor 上 disable interrupts（關閉中斷）**
- 目前執行的程式就**不會被搶占**，可以安心執行 CS。
- 但在 **multiprocessor** 上**通常太沒效率**：要通知所有處理器關中斷，很耗時，也會延遲進入 CS、影響系統效率。

**三種硬體支援**：
1. **6.4.1 Memory barriers（記憶體屏障）**
2. **6.4.2 Hardware instructions（硬體指令）**：`test_and_set()`、`compare_and_swap()`
3. **6.4.3 Atomic variables（原子變數）**

### 6.4.1 Memory Barriers（記憶體屏障）

（針對 **shared-memory multiprocessor**）

**Memory model（記憶體模型）**：電腦架構對應用程式所做的**記憶體保證**。分成兩種：

| 模型 | 中文 | 說明 |
|---|---|---|
| **Strongly ordered** | 強排序 | 一個處理器對記憶體的修改，**立刻**對所有其他處理器可見 |
| **Weakly ordered** | 弱排序 | 一個處理器對記憶體的修改，**不一定立刻**對其他處理器可見 |

**Memory barrier**：一個**指令**，強迫任何記憶體的變更**傳播（propagate）出去、對所有其他處理器可見**。
- 執行 memory barrier 時，系統保證**在它之前的所有 load、store 都完成**，才會執行之後的 load、store。
- 所以即使指令被 reorder，也**不會跨過 barrier**。

> 📌 投影片例子：在 flag／x 例子加上 memory barrier，確保 Thread 1 輸出 100：
>
> | Thread 1 | Thread 2 |
> |---|---|
> | `while (!flag)` | `x = 100;` |
> | `    memory_barrier();` | `memory_barrier();` |
> | `print x` | `flag = true;` |
>
> - Thread 2 的 barrier 保證 `x = 100` 一定在 `flag = true` **之前**完成。
> - Thread 1 的 barrier 保證 `flag` 的讀取在 `x` 的讀取**之前**完成。

> 📌 投影片例子：**Peterson's solution 加上 memory barrier**
> ```c
> while (true) {
>     flag[i] = true;
>     memory_barrier();   // 確保 flag 的修改對所有處理器可見後，才寫 turn
>     turn = j;
>     while (flag[j] && turn == j)
>         ;
>         /* critical section */
>     flag[i] = false;
>         /* remainder section */
> }
> ```

> 💡 補充：memory barrier 是**非常低階**的操作，通常只有 kernel 開發者在寫特殊的互斥程式碼時才會用到；一般應用程式設計師用的是下面更高階的工具。

### 6.4.2 Hardware Instructions（硬體指令）

現代電腦提供特殊的**原子（atomic）硬體指令**——整個指令是**一個不可中斷的單位（one uninterruptible unit）**：
- **`test_and_set()`**
- **`compare_and_swap()`**

> 💡 補充：「原子」的意思是，即使兩個 CPU **同時**對同一個記憶體位置執行 `test_and_set()`，硬體也會讓它們**依某個順序一個一個執行**，不會交錯。

#### `test_and_set()` ⭐

**原子地**測試並修改一個 word 的內容：
```c
boolean test_and_set(boolean *target) {
    boolean rv = *target;   // test：讀出舊值
    *target = TRUE;         // set：設成 TRUE
    return rv;              // 回傳舊值
}
```

> 📌 投影片例子：
> ```c
> boolean lock1 = FALSE;
> boolean lock2 = FALSE;
> lock2 = test_and_set(&lock1);
> printf("%d %d", lock1, lock2);
> ```
> 執行後 `lock1 = TRUE`（被 set 了）、`lock2 = FALSE`（拿到舊值），輸出 **`1 0`**（投影片標 T F）。

**用 `test_and_set()` 實作互斥**：
```c
boolean lock = FALSE;   // 共享，初始為 FALSE

do {
    while (test_and_set(&lock))
        ;   /* do nothing */
        /* critical section */
    lock = FALSE;
        /* remainder section */
} while (TRUE);
```

**運作原理**：
- `lock == FALSE` 時呼叫 → 回傳 FALSE（離開迴圈，進入 CS），同時 lock 變 TRUE。
- `lock == TRUE` 時呼叫 → 回傳 TRUE（繼續迴圈），lock 還是 TRUE。
- 因為是原子指令，**只有第一個**把 lock 從 FALSE 變 TRUE 的人能拿到 FALSE。

滿足：mutual exclusion、progress。
**不滿足 bounded waiting**：可能有 process **永遠搶不到**進入 CS 的機會（就像搶頭香）。

#### `compare_and_swap()`（CAS）⭐

原子地**比較並交換**兩個 word 的內容：
```c
int compare_and_swap(int *value, int expected, int new_value) {
    int temp = *value;            // 讀出舊值
    if (*value == expected)       // test：是我預期的值嗎？
        *value = new_value;       // set：是的話才改
    return temp;                  // 永遠回傳舊值
}
```

> 📌 投影片例子：`compare_and_swap(&lock, 0, 1)`——如果 lock 是 0（F）就改成 1（T），回傳原本的 0。

**用 `compare_and_swap()` 實作互斥**：
```c
int lock = 0;   // 共享，初始為 0

while (true) {
    while (compare_and_swap(&lock, 0, 1) != 0)
        ;   /* do nothing */
        /* critical section */
    lock = 0;
        /* remainder section */
}
```

- 第一個呼叫的 process 看到 lock = 0 → 改成 1，回傳 0 → 進入 CS。
- 其他 process 看到 lock = 1 → 不改，回傳 1 → 繼續等。
- 離開時把 lock 設回 0。

同樣**不滿足 bounded waiting**。

> ⚠️ 投影片第 70、71 頁函式名稱寫成 `compare and swap`（少了底線），正確是 `compare_and_swap`。

> 💡 補充：`test_and_set` vs. `compare_and_swap`
> - `test_and_set` **不管原本是什麼，一律設成 TRUE**。
> - `compare_and_swap` **只有在等於 expected 時才改**，比較彈性，可以拿來做「如果沒被別人改過，才更新」這種更新（例如下面的 atomic increment）。x86 的 `cmpxchg` 指令就是 CAS。

#### Bounded-Waiting Mutual Exclusion with `compare_and_swap()` ⭐

這個版本**三個條件都滿足（satisfies all）**。

共享變數：
```c
boolean waiting[n];   // 初始全為 false；waiting[i] = true 表示 Pi 在等
int lock;             // 初始為 0
```

```c
while (true) {
    /* ── entry section ── */
    waiting[i] = true;
    key = 1;                                   // key 是 Pi 自己的區域變數
    while (waiting[i] && key == 1)
        key = compare_and_swap(&lock, 0, 1);
    waiting[i] = false;

        /* critical section */

    /* ── exit section：找下一個在等的人 ── */
    j = (i + 1) % n;
    while ((j != i) && !waiting[j])
        j = (j + 1) % n;
    if (j == i)
        lock = 0;            // 沒人在等 → 打開鎖
    else
        waiting[j] = false;  // 有人在等 → 直接把「進入權」交給 Pj（鎖不打開）

        /* remainder section */
}
```

> ⚠️ 投影片第 73 頁 exit section 的條件寫成 `while ((j = i) && !waiting[j])`，應為 **`j != i`**（`j = i` 是賦值，迴圈會出錯）。`if (j == i) then ...` 中的 `then` 是虛擬碼寫法，C 語言沒有 `then`。

**怎麼滿足三個條件？**

| 條件 | 原因 |
|---|---|
| **Mutual exclusion** | Pi 只有在 `key == 0`（自己搶到鎖）**或** `waiting[i] == false`（別人把進入權交給它）時才能進入。`key` 只有第一個 CAS 成功的人會拿到 0；`waiting[j] = false` 每次只會設給一個人，而且這時鎖沒打開。 |
| **Progress** | 離開的 process 要嘛把 `lock` 設成 0，要嘛把某個等待者的 `waiting[j]` 設成 false，兩者都會讓一個等待者進入。 |
| **Bounded waiting** | 離開時**依序掃描** i+1, i+2, …, n−1, 0, 1, …, i−1（循環順序），找到第一個在等的就交給它。所以任何等待中的 process **最多等 n − 1 輪**就會輪到它。 |

> 💡 補充例子：這就是投影片的「**抽號碼牌**」概念——出來的人不是把門打開讓大家搶，而是**照座位順序叫下一位**。如果都沒人等才把門打開。

### 6.4.3 Atomic Variables（原子變數）

`compare_and_swap()` 這類指令通常不會直接拿來給應用程式用，而是當作**建構其他同步工具的基礎（building blocks）**。

其中一種工具是 **atomic variable**：對**基本資料型別**（如 integer、boolean）提供**原子（不可中斷）的操作**。大多數支援 atomic variable 的系統會提供特殊的 atomic 資料型別，以及存取、操作它們的函式。

> 📌 投影片例子：對 atomic 變數 `sequence` 做 `increment()`，保證不會被中斷：
> ```c
> increment(&sequence);
> ```
> `increment()` 可以用 CAS 實作：
> ```c
> void increment(atomic_int *v) {
>     int temp;
>     do {
>         temp = *v;                                  // 讀目前的值
>     } while (temp != compare_and_swap(v, temp, temp + 1));
>     // 如果讀完到寫入之間被別人改過（CAS 回傳值 ≠ temp），就重來
> }
> ```
>
> ⚠️ 投影片第 75 頁的 while 條件多了一個左括號：`while (temp != (compare_and_swap(v,temp,temp+1));`。

> 💡 補充：這樣就能解決開頭的 `counter++` 問題——把 `counter` 宣告成 atomic，`counter++` 就不會再有 race condition。
> 但 atomic variable **只能保護單一變數的更新**，**不能解決所有 race condition**。例如 bounded buffer 中「檢查 `counter` 再放資料」是**多個步驟**，還是需要 mutex 或 semaphore。
> 實際例子：C11 的 `<stdatomic.h>`（`atomic_int`、`atomic_fetch_add`）、Java 的 `AtomicInteger`、Linux kernel 的 `atomic_t`。

---

## 6.5 Mutex Locks（互斥鎖）

### 為什麼需要 mutex lock

用 `test_and_set()`、`compare_and_swap()` 的硬體解法**很複雜**，而且一般**應用程式設計師通常無法直接使用（inaccessible，難以使用的）**。
→ **OS 設計者建立更高階的軟體工具**來解決 critical section problem。

### Mutex lock 的概念 ⭐

最簡單的工具是 **mutex lock**（mutex = **mut**ual **ex**clusion）。
- 用 mutex lock 保護 **critical region（臨界區域）**，以防止 race condition。
- Process 在**進入** CS 前必須 **acquire（取得）** 鎖，**離開** CS 時 **release（釋放）** 鎖。
- `acquire()` 和 `release()` 的呼叫**必須是原子的**——通常用硬體原子指令（如 CAS）實作。

```c
boolean available = true;   // 鎖是否可用

acquire() {
    while (!available)
        ;   /* busy wait */
    available = false;
}

release() {
    available = true;
}
```

使用方式：
```c
while (true) {
    acquire lock
        critical section
    release lock
        remainder section
}
```

> 💡 補充例子：mutex lock 就像**廁所門上的鎖**——進去鎖上（acquire），出來打開（release）。門鎖著時其他人只能在外面等。
> 實際 API：Pthreads 的 `pthread_mutex_lock()`／`pthread_mutex_unlock()`、Java 的 `ReentrantLock`。

### Busy Waiting 與 Spinlock ⭐

**Busy waiting（忙碌等待）**：一個 process 在 CS 中時，其他想進入的 process 必須在 `acquire()` 中**不斷地跑迴圈**。

- **問題**：在真實的 multiprogramming 系統中，一個 CPU core 由很多 process 共用，busy waiting **浪費了 CPU cycles**，這些時間本來可以給其他 process 做有用的事。
- 這種 mutex lock 又叫做 **spinlock（自旋鎖）**——process 在等待鎖時一直「**spin（旋轉）**」。

> 📌 投影片圖示：**Uniprocessor 使用 spinlock**
> 只有一個 CPU，process 1 在 CS 中，process 2 在 `acquire()` 中空轉——它轉得越久，process 1 越沒有 CPU 可以把 CS 做完並 release。**浪費 CPU cycles**。

#### Spinlock 什麼時候有用？

在 **multicore 系統**中，如果鎖**預期只會被持有很短的時間（short duration）**，spinlock 很有用：
- 一個 thread 在一個處理器上 spin，另一個 thread 在**另一個處理器**上執行它的 CS。
- 等待鎖時**不需要 context switch**，而 context switch 可能要花相當多時間。

> 📌 投影片圖示：**Multiprocessor 使用 spinlock（short CS）**
> 兩個 CPU，process 1 在 CPU 1 上執行 CS，process 2 在 CPU 2 上 spin；CS 很短，process 1 很快 release，process 2 立刻進入，省掉 context switch。

> 💡 補充：判斷原則——**等待時間 < 兩次 context switch 的時間**，就用 spinlock 比較划算。Linux kernel 在 SMP 上大量使用 spinlock 保護短時間的 kernel 資料結構操作。

---

## 6.6 Semaphores（號誌）

Mutex lock 被認為是**最簡單**的同步工具。**Semaphore** 是一個**更強大（robust）**的同步工具，可以提供更精細（sophisticated）的方式讓 process 同步。

### 定義 ⭐⭐

**Semaphore S** 是一個**整數變數**，除了初始化之外，**只能透過兩個標準的原子操作**存取：

| 操作 | 別名 | 荷蘭文由來 | 作用 |
|---|---|---|---|
| **`wait()`** | **P 操作** | *proberen*（測試，to test） | 等到 S > 0，然後 S−− |
| **`signal()`** | **V 操作** | *verhogen*（增加，to increment） | S++ |

```c
wait(S) {
    while (S <= 0)
        ;   // busy wait
    S--;
}

signal(S) {
    S++;
}
```

**Semaphore 值的修改必須是不可分割的（indivisible）**：一個 process 在修改 semaphore 值時，其他 process 不能同時修改同一個 semaphore；而在 `wait(S)` 中，對 `S <= 0` 的測試和 `S--` 也必須**不被中斷**地執行。

> 💡 補充：P/V 是荷蘭計算機科學家 **Edsger Dijkstra** 提出 semaphore 時用的名稱。

> 📌 投影片圖示：兩個 CPU 上的 process 都用 `wait(S)` → CS → `signal(S)` 存取共享資料，semaphore S 放在 RAM 中；展開成程式碼就是 `while (S <= 0); S--;` → CS → `S++;`。

### 6.6.1 Semaphore 的兩種類型 ⭐

| 類型 | 中文 | 值的範圍 | 初始值 | 用途 |
|---|---|---|---|---|
| **Binary semaphore** | 二元號誌 | 只能是 **0 或 1** | **1** | 行為類似 **mutex lock**，提供互斥；可解決**多個 process** 的 critical section problem |
| **Counting semaphore** | 計數號誌 | **不受限制**的整數範圍 | **可用資源的數量** | 控制存取一種有**有限個 instance** 的資源 |

> 💡 補充例子：**counting semaphore = 停車場剩餘車位看板**
> 停車場有 50 個車位，semaphore 初始值為 50。每台車進場前 `wait()`（剩餘 −1），出場時 `signal()`（剩餘 +1）。剩 0 的時候，新來的車只能在外面等。

### Semaphore 的兩種用法

#### 用法 (1)：Mutual Exclusion（互斥）

📌 投影片例子：n 個 process 的 critical-section problem
```c
semaphore mutex = 1;   // 共享，初始為 1

do {
    wait(mutex);
        /* critical section */
    signal(mutex);
        /* remainder section */
} while (TRUE);
```

> 💡 補充：第一個 process 執行 `wait(mutex)`，mutex 從 1 變 0，進入 CS；其他 process 執行 `wait(mutex)` 時看到 0，只能等；第一個出來 `signal(mutex)`，mutex 變回 1，下一個才能進。

#### 用法 (2)：Synchronization（同步／控制執行順序）⭐

Semaphore 可以當作一般的同步工具，控制 process 間的**執行順序**。做法是用**初始值為 0** 的 semaphore。

📌 投影片例子：**要求 S1 先執行，然後才執行 S2**
```c
semaphore synch = 0;   // 共享，初始為 0
```

| Process P1 | Process P2 |
|---|---|
| `S1;` | `wait(synch);` |
| `signal(synch);` | `S2;` |

- 如果 P2 先跑：`wait(synch)` 看到 0 → 等。
- P1 執行完 S1 後 `signal(synch)` → synch 變 1 → P2 才能通過，執行 S2。
- 所以**不管誰先被排程，S2 一定在 S1 之後**。

> 💡 補充例子：**接力賽交棒**——第二棒（P2）站在起跑線等（`wait`），第一棒（P1）跑完（S1）把棒子交出去（`signal`），第二棒才能起跑（S2）。

> 💡 補充：**記住初始值的意義**
> - 初始值 **1** → 互斥（一次讓一個進去）
> - 初始值 **0** → 排順序（一定要等別人先 signal）
> - 初始值 **n** → 有 n 個資源可用

### 6.6.2 Semaphore Implementation（實作）

#### Busy waiting 的版本

📌 投影片把兩種 busy waiting 的實作並列：

| Mutex lock 的實作 | Semaphore 的實作 |
|---|---|
| `acquire() { while (!available); available = false; }` | `wait(S) { while (S <= 0); S--; }` |
| `release() { available = true; }` | `signal(S) { S++; }` |

兩者都是 **busy waiting**。

> 📌 投影片圖示：
> - **Multiprocessor（busy waiting，short CS）**：CS 很短時，在另一個 CPU 上 spin 一下就好，可以接受。
> - **Multiprocessor（blocking semaphore，long CS）**：CS 很長時，與其一直 spin 浪費 CPU，不如讓等待的 process **去睡覺（block）**，把 CPU 讓給別人。

#### 不用 busy waiting 的版本：Blocking Semaphore ⭐⭐

用 **sleep（睡眠）** 與 **wakeup（喚醒）** 的概念克服 busy waiting：

**Process 必須在 semaphore 上等待時**：
1. 把 process 放進這個 semaphore 的 **waiting queue（等待佇列）**
2. 把 process 的狀態切換成 **waiting state（等待狀態）**
3. 把控制權交給 **CPU scheduler（CPU 排程器）**
4. 排程器選另一個 process 執行

**Process 執行 signal 時**：
- **wakeup（喚醒）**一個在等的 process：把它的狀態改成 **ready**，
- 放進 **ready queue（就緒佇列）**。

Semaphore 定義成 C 的 struct：
```c
typedef struct {
    int value;
    struct process *list;   // 每個 semaphore 都有一個相關的 waiting queue
} semaphore;
```

假設 OS 提供兩個基本 system call：
- **`sleep()`**：暫停（suspend）呼叫它的 process。
- **`wakeup(P)`**：恢復被暫停的 process P 的執行。

```c
void wait(semaphore *S) {
    S->value--;
    if (S->value < 0) {
        add this process to S->list;
        sleep();          // 在 waitQ 上等待，發生 context switch
    }
}

void signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) {
        remove a process P from S->list;
        wakeup(P);        // 從 waitQ 移到 readyQ
    }
}
```

**重點**：
- 這個版本的 `value` **可以是負的**！**如果 semaphore 值是負的，它的絕對值（magnitude）就是正在這個 semaphore 上等待的 process 數量**。
- 為了確保 **bounded waiting**，waiting queue 用 **FIFO queue** 維護。

> 💡 補充例子：`mutex` 初始為 1，P1、P2、P3 依序執行 `wait(mutex)`：
>
> | 動作 | value | 結果 | waiting queue |
> |---|---|---|---|
> | 初始 | 1 | | 空 |
> | P1 `wait` | 0 | 0 不小於 0 → **P1 進入 CS** | 空 |
> | P2 `wait` | −1 | < 0 → **P2 睡覺** | P2 |
> | P3 `wait` | −2 | < 0 → **P3 睡覺** | P2, P3 |
> | P1 `signal` | −1 | ≤ 0 → **喚醒 P2** | P3 |
> | P2 `signal` | 0 | ≤ 0 → **喚醒 P3** | 空 |
> | P3 `signal` | 1 | > 0 → 不用喚醒人 | 空 |
>
> value = −2 時，剛好有 **2** 個 process 在等。

> 💡 補充：為什麼 `signal` 的條件是 `<= 0` 而不是 `< 0`？因為已經先 `value++` 了。如果加完後 `value <= 0`，代表加之前 `value < 0`，也就是**原本有人在等**，所以要叫醒一個。

### Signal 與 Wait 必須原子地執行 ⭐

**沒有兩個 process 能同時對同一個 semaphore 執行 `wait()` 和 `signal()`**——這本身就是一個 critical-section problem：`wait` 和 `signal` 的程式碼要放在 critical section 裡。

| 環境 | 做法 |
|---|---|
| **Single-processor（單處理器）** | 執行 `wait()`、`signal()` 時 **disable interrupt（關閉中斷）**。中斷被禁止後，不同 process 的指令就不會交錯，只有目前的 process 執行，直到中斷重新開啟、排程器重新取得控制權。 |
| **Multicore（多核心）** | 必須在**每個 core 上都關閉中斷**，否則不同 core 上的 process 的指令仍會任意交錯。但這很困難，而且會**嚴重降低效能**。因此 **SMP 系統必須提供其他鎖定技術**——例如 **`compare_and_swap()` 或 spinlocks**——來確保 `wait()` 和 `signal()` 原子地執行。 |

> 💡 補充：所以 blocking semaphore **並沒有完全消除 busy waiting**——它把 busy waiting 從「應用程式的整個 CS」縮小到「`wait()`／`signal()` 本身那幾行程式」。這段很短，所以 spin 一下的代價很小。

### 為什麼 spinlock 不適合單處理器，卻常用在多處理器？⭐

**因為能讓 process 跳出 spinlock 的條件，只能由另一個 process 執行才能達成。**

| 系統 | 說明 |
|---|---|
| **Uniprocessor** | 如果 spin 的 process **不讓出處理器**，其他 process 就**沒有機會**改變那個讓第一個 process 能前進的條件 → 白白空轉直到時間片用完。 |
| **Multiprocessor** | 其他 process 在**其他處理器**上執行，可以改變程式狀態，把第一個 process 從 spinlock 中放出來。 |

> 📌 投影片圖示：Uniprocessor 上用 spinlock busy waiting（只有一個 CPU，等待者空轉）vs. Multiprocessor 上用 spinlock busy waiting（兩個 CPU，持有者在另一個 CPU 上把 CS 做完）。

> 💡 補充例子：你在家裡等外送，**一個人（單處理器）**一直盯著門口不做別的事，外送員也不會因此比較快到——而且如果「開門」需要你自己去做，你一直盯著反而什麼都沒發生。**兩個人（多處理器）**時，室友正在門口拿外送，你在旁邊等幾秒就好，不用特地去睡一覺再被叫醒。

---

## 6.7 Monitors（監視器）

### 為什麼需要 monitor

Semaphore 方便又有效，但**用錯會造成 timing errors（時序錯誤）**——可能是**誠實的程式錯誤（honest programming error）**，也可能是**不合作的程式設計師（uncooperative programmer）**。而且這類錯誤只在**特定的執行順序**下才會出現，很難重現和除錯。
→ 引入**高階語言結構（high-level language construct）**：**monitor**。

### 📌 投影片例子：Semaphore 的錯誤用法

| 寫法 | 結果 |
|---|---|
| `signal(mutex);` … CS … `wait(mutex);`（順序顛倒） | **破壞互斥（violate mutual exclusion）**：多個 process 可能同時進入 CS |
| `wait(mutex);` … CS … `wait(mutex);`（signal 寫成 wait） | **永久阻塞（permanently block）**：第二個 wait 永遠等不到，發生 deadlock |
| 少了 `wait(mutex);` … CS … `signal(mutex);` | **破壞互斥** |
| `wait(mutex);` … CS … 少了 `signal(mutex);` | **其他 process 永遠進不去**（deadlock） |

> 💡 補充：投影片第三、四欄只畫了 `wait(mutex)` 或 `signal(mutex)` 其中一個，問「violate mutual exclusion or cause deadlock?」。答案：**漏掉 `wait`** → 破壞互斥；**漏掉 `signal`** → 鎖永遠不釋放，其他 process 永久阻塞。

### 6.7.1 Monitor Usage（使用方式）⭐

**Monitor** 是一種**高階同步結構**，提供方便又有效的 process 同步機制。
- **Monitor type** 是一種 **ADT（abstract data type，抽象資料型別）**，包含一組由程式設計師定義的操作，這些操作**在 monitor 內自動提供互斥**。

Monitor 的語法：
```
monitor monitor-name
{
    // shared variable declarations

    function P1(...) {
        ...
    }
    function P2(...) {
        ...
    }
    ...
    function Pn(...) {
        ...
    }
    initialization_code(...) {
        ...
    }
}
```

**Monitor 的特性**：
- Monitor type 宣告：
  - 定義該 type 一個 instance **狀態**的**變數**；
  - 操作這些變數的**函式本體**。
- Monitor 的**區域變數只能被 monitor 內的區域函式存取**（封裝）。
- **Monitor 結構保證同一時間只有一個 process 能在 monitor 內活躍（active）**。
  - **程式設計師不需要自己寫**這個同步限制。
- 但**還不夠強大**，無法描述某些同步方式 → 需要 condition variable。

> 📌 投影片圖示：**Schematic View of a Monitor（monitor 的示意圖）**——monitor 入口有一條 **entry queue（進入佇列）**，裡面是 shared data、operations 和 initialization code；一次只有一個 process 在裡面。

> 💡 補充例子：monitor 就像**只有一個櫃檯人員的銀行窗口**——你只能透過窗口提供的服務（函式）辦事，不能自己走進金庫拿錢（區域變數不能直接存取）；而且窗口一次只服務一個人（自動互斥），其他人在門口排隊（entry queue）。
> 實際例子：**Java** 的每個物件都可以當 monitor 用——`synchronized` 方法一次只允許一個 thread 執行，搭配 `wait()`／`notify()` 就是 condition variable。

### Condition Construct（條件變數）⭐

為了讓 process **能在 monitor 內等待**，要宣告 **condition variable（條件變數）**：
```
condition x, y;
```
需要**特製的（tailor-made）**同步方式時，程式設計師可以定義一個或多個 condition 型別的變數。

Condition variable 只有兩個操作：

| 操作 | 作用 |
|---|---|
| **`x.wait()`** | 呼叫它的 process 被**暫停（suspend）**，直到另一個 process 呼叫 `x.signal()` |
| **`x.signal()`** | **恰好恢復一個**被暫停的 process。**如果沒有 process 被暫停，`signal()` 沒有任何效果** |

> 📌 投影片圖示：**Monitor with Condition Variables**——除了 entry queue，每個 condition（x、y）各自有一條等待佇列（queues associated with x, y conditions）。

#### ⭐ Condition variable 的 `signal()` vs. Semaphore 的 `signal()`

| | Semaphore `signal()` | Condition `x.signal()` |
|---|---|---|
| 沒人在等時 | **S++，會被記住**，之後的 `wait()` 可以直接通過 | **沒有效果**，不會被記住 |
| 有沒有值 | 有整數值 | **沒有值**，只是一條等待佇列 |

> 💡 補充例子：semaphore 的 signal 像**留言**——就算對方不在，回來還看得到；condition 的 signal 像**當面叫人**——沒人在旁邊等，叫了就白叫。

### Condition Variables Choices：誰先執行？

如果 process P 呼叫 `x.signal()`，而 Q 正在 `x.wait()` 中被暫停，接下來該怎麼辦？
**如果 Q 被恢復，P 就必須等**（否則 monitor 內同時有兩個 active process）。

| 選項 | 中文 | 做法 |
|---|---|---|
| **Signal and wait** | 發出信號後等待 | **P 等待**，直到 Q 離開 monitor 或等待另一個 condition |
| **Signal and continue** | 發出信號後繼續 | **Q 等待**，直到 P 離開 monitor 或等待另一個 condition |

- 兩者**各有優缺點**，由程式語言實作者決定。
- **Concurrent Pascal** 採**折衷**：P 執行 `signal` 後**立刻離開 monitor**，Q 被恢復。
- Monitor 也在其他語言中實作，包括 **C#、Java、Erlang**。

> 💡 補充：**Signal and continue** 時，Q 醒來後條件**可能已經又被別人改掉了**，所以實務上（例如 Java、Pthreads）等待時要用 `while` 而不是 `if` 重新檢查條件：`while (!condition) x.wait();`

### 6.7.2 用 Semaphore 實作 Monitor

（採用 **signal and wait** 的語意）

**變數**：
```c
semaphore mutex;      // 初始為 1，保證 monitor 的互斥
semaphore next;       // 初始為 0，讓「發出 signal 的 process」在這裡暫停
int next_count = 0;   // 在 next 上暫停的 process 數量
```

**每個 monitor 函式 F 都被替換成**：
```c
wait(mutex);
    ...
    body of F;
    ...
if (next_count > 0)
    signal(next);     // 有 signaler 在等 → 優先讓它回來
else
    signal(mutex);    // 否則才讓外面的人進來
```
→ **保證 monitor 內的互斥**。

**每個 condition variable x 都有**：
```c
semaphore x_sem;   // 初始為 0
int x_count = 0;   // 在 x 上等待的 process 數量
```

| `x.wait()` | `x.signal()` |
|---|---|
| `x_count++;` | `if (x_count > 0) {` |
| `if (next_count > 0)` | `    next_count++;` |
| `    signal(next);` | `    signal(x_sem);` |
| `else` | `    wait(next);` |
| `    signal(mutex);` | `    next_count--;` |
| `wait(x_sem);` | `}` |
| `x_count--;` | |

**怎麼讀**：
- **`x.wait()`**：我要在 x 上等了，先把 monitor 的使用權交出去（有 signaler 在等就交給它，否則打開 mutex），然後在 `x_sem` 上睡覺。
- **`x.signal()`**：如果有人在 x 上等，就叫醒一個（`signal(x_sem)`），然後**自己去 `next` 上睡覺**（signal and wait），等被叫醒的 process 離開或再去等時才回來。沒人在等就什麼都不做（符合「沒人等時 signal 無效」）。

### 6.7.3 Resuming Processes Within a Monitor（monitor 內恢復 process 的順序）

有好幾個 process 在 condition x 上等待時，`x.signal()` 要叫醒誰？
- 最簡單是 **FCFS**，但不一定適合。
- **Conditional-wait construct（條件等待結構）**：
  ```
  x.wait(c)
  ```
  - **c** 是執行 `wait()` 時計算的**整數運算式**。
  - c 的值稱為 **priority number（優先序號）**，跟暫停的 process 名稱一起存起來。
  - 執行 `x.signal()` 時，**priority number 最小（最高優先權）**的 process 先被恢復。

#### 📌 投影片例子：ResourceAllocator monitor（Fig. 6.14）

控制**單一資源**在多個競爭 process 之間的配置。要使用資源的 process 必須遵守這個順序：
```
R.acquire(t);       // t = 預計使用資源的最長時間
    ...
    access the resource;
    ...
R.release();
```
其中 R 是 ResourceAllocator 型別的 instance。**釋放的資源會分配給「請求時間最短」的等待 process**。

```
monitor ResourceAllocator
{
    boolean busy;
    condition x;

    void acquire(int time) {
        if (busy)
            x.wait(time);   // 用預計使用時間當 priority number
        busy = TRUE;
    }

    void release() {
        busy = FALSE;
        x.signal();         // 叫醒 time 最小的那個
    }

    initialization_code() {
        busy = FALSE;
    }
}
```

> 💡 補充：這其實就是把第 5 章的 **SJF（shortest-job-first）** 概念用在資源配置上——誰用得最短誰先拿。

### 要正確使用 Monitor

Monitor 也不是萬能的。要確保系統正確，必須檢查兩個條件：
1. **User process 必須永遠以正確的順序呼叫 monitor**（例如先 `acquire` 再 `release`，不能沒 acquire 就用資源，也不能 acquire 了不 release）。
2. **必須確保不合作的 process 不會無視 monitor 提供的互斥關卡（mutual-exclusion gateway）**，不經過存取協定就直接存取共享資源。

> 💡 補充：monitor 只能保護「放在它裡面」的資料。如果資源本身在 monitor 外面（像上面的 ResourceAllocator，monitor 只管 `busy` 這個旗標），就要靠程式設計師守規矩。

---

## 6.8 Liveness（活性）

Process 在試著取得 mutex lock 或 semaphore 這類同步工具時，可能要**無限期等待（wait indefinitely）**。
無限期等待**違反了**本章開頭提到的 **progress** 與 **bounded-waiting** 條件。

**Liveness（活性、活躍性）**：系統必須滿足的一組**特性（properties）**，以確保 process 在執行的生命週期中能**持續前進（make progress）**。
**Indefinite waiting（無限期等待）**就是一種 **liveness failure（活性失敗）**的例子。

### 6.8.1 Deadlock（死結）⭐

**Deadlock**：兩個或更多 process **無限期地等待**一個**只能由其中某個等待中的 process 引發**的事件。

> 📌 投影片例子：S 和 Q 是兩個 semaphore，初始值都是 1
>
> | P0 | P1 |
> |---|---|
> | `wait(S);` | `wait(Q);` |
> | `wait(Q);` | `wait(S);` |
> | … | … |
> | `signal(S);` | `signal(Q);` |
> | `signal(Q);` | `signal(S);` |
>
> 執行順序：
> 1. P0：`wait(S)` → 通過（S = 0）
> 2. P1：`wait(Q)` → 通過（Q = 0）
> 3. P0：`wait(Q)` → **block**（等 P1 signal Q）
> 4. P1：`wait(S)` → **block**（等 P0 signal S）
>
> **P0 和 P1 死結了！** 兩個都在等只有對方能執行的 `signal()`。

> 📌 投影片例子：**兩個任務之間的死結**——Process1 已分配到 **printer（印表機）**又請求 **scanner（掃描器）**；Process2 已分配到 scanner 又請求 printer。多個並行的執行單位因為**永遠無法滿足的資源需求**而被永久阻塞。

**Deadlocked state（死結狀態）**：一組 process 中，**每一個**都在等待一個**只能由這組中另一個 process 引發**的事件。

> 💡 補充：上面 semaphore 的例子只要讓兩個 process **用相同順序**取得 S 和 Q（都先 S 後 Q），就不會死結。死結的完整處理方法（四個必要條件、預防、避免、偵測、復原）在 **第 8 章 Deadlocks**。

### 6.8.2 Priority Inversion（優先權反轉）⭐⭐

**Priority inversion**：當**較低優先權**的 process 持有**較高優先權** process 需要的鎖時，產生的排程問題。

**經典情境**：三個 process 的優先權 **L < M < H**。
- H 需要的資源目前正被 L 存取 → H 必須等 L 釋放。
- 但 **M 可以搶占 L**（M 比 L 高）→ L 沒辦法執行、沒辦法釋放資源。
- 結果：**M（跟資源無關）影響了 H 要等多久**——等於 M 間接比 H 還優先。

**解法：Priority-inheritance protocol（優先權繼承協定）**
- 讓持有資源的低優先權 process **暫時繼承（inherit）**等待它的高優先權 process 的優先權，
- 這樣**中優先權的 process 就不能搶占它**。
- 用完資源後，再恢復原本的優先權。

#### 📌 投影片圖示：Preemptive Priority-Based Scheduling

Task1（低）執行中 → Task2（中）到達搶占 → Task3（高）到達再搶占 → Task3 結束後 Task2 繼續 → Task2 結束後 Task1 繼續。這是**正常**的優先權排程。

#### 📌 投影片圖示：Priority Inversion Example（有界的反轉）

| 時間 | 事件 |
|---|---|
| t1 | **LOW** 執行，**Acquire** 資源 |
| t2 | **HIGH** 到達，搶占 LOW |
| t3 | HIGH 要 **Acquire** 同一個資源 → 被 LOW 擋住，block；LOW 繼續執行 |
| t4 | LOW **Release** 資源 → HIGH 立刻取得資源並執行 |
| t5 | HIGH **Release** 並執行完 |
| t6 | LOW 繼續 |

t3–t4 這段，**高優先權在等低優先權**——這就是 priority inversion。這裡反轉的時間**有上限**（就是 LOW 的 CS 長度）。

> 📌 投影片定義：**A situation in which a low-priority task executes while a higher priority task waits on it due to resource contentions（資源競爭）.**

#### 📌 投影片圖示：Unbounded Priority Inversion Example（無界的反轉）

| 時間 | 事件 |
|---|---|
| t1 | LOW Acquire 資源 |
| t2 | HIGH 到達搶占 LOW |
| t3 | HIGH 要 Acquire → block，LOW 繼續 |
| t4 | **MEDIUM 到達，搶占 LOW**（MEDIUM 跟資源無關） |
| t4–t5 | MEDIUM 執行（圖中標 **unbounded**：可能很久，甚至有更多中優先權任務接著來） |
| t6 | MEDIUM 結束，LOW 繼續並 Release |
| t7 | HIGH 終於取得資源 |
| t8 | HIGH Release |

**Priority inversion 的時間 = LOW 的 CS ＋ 所有 MEDIUM 的執行時間 → 沒有上限（unbounded）**。

#### 📌 投影片圖示：Priority Inheritance Protocol Example

| 時間 | 事件 |
|---|---|
| t1 | LP-task（低）Acquire 資源 |
| t2 | HP-task（高）到達搶占 |
| t3 | HP-task 要 Acquire → block；**LP-task 繼承 HIGH 的優先權**，以高優先權執行 |
| t3–t4 | 這段期間 MEDIUM 到達也**無法搶占**（LP-task 現在是 HIGH） |
| t4 | LP-task Release → **恢復 LOW 優先權**；HP-task 取得資源 |
| t5 | HP-task Release、執行完 |
| t6 | LP-task 繼續 |

→ Priority inversion 的時間被限制在 **LP-task 的 CS 長度**，回到有界的情況。

> 💡 補充例子（真實事件）：**1997 年 NASA 火星探測車 Mars Pathfinder**
> 探測車登陸後不斷自動重開機。原因就是 priority inversion：低優先權的氣象資料任務持有一個共享資訊匯流排的 mutex，高優先權的匯流排管理任務在等它，而中優先權的通訊任務一直搶占低優先權任務。高優先權任務等太久，**watchdog timer** 認為系統當掉，觸發重開機。
> 工程師從地球遠端打開 VxWorks 的 **priority inheritance** 選項後，問題就解決了。

> 💡 補充：priority inversion 是**跟排程（第 5 章）和同步（本章）交互作用**產生的問題，常考「為什麼 M 會讓 H 等更久」「怎麼解」。

---

## 6.9–6.10 Evaluation 與 Summary

> 💡 補充：投影片的大綱列了 6.9 Evaluation 和 6.10 Summary，但沒有對應的內容頁。以下依本章目標「評估工具在 low-、moderate-、high-contention 情境下的表現」做簡短整理，供參考。

| 競爭程度 | 說明 | 比較適合 |
|---|---|---|
| **Uncontended（無競爭）** | 幾乎沒人跟你搶 | CAS／atomic 和傳統鎖都很快，CAS 略快 |
| **Moderate contention（中度競爭）** | 偶爾有人搶 | **CAS 型的做法通常比傳統鎖快**：CAS 失敗只是重試幾次，傳統鎖可能要讓 thread 睡覺再喚醒（context switch） |
| **High contention（高度競爭）** | 很多人一直搶 | **傳統的 blocking 鎖（mutex、semaphore）通常比較好**：CAS 會一直失敗重試、浪費 CPU |

**工具選擇的大方向**：
- 只更新**單一變數**（例如計數器）→ **atomic variable**。
- 保護**短的 CS**、在**多核心**上 → **spinlock**。
- 保護**長的 CS** → **blocking 的 mutex／semaphore**。
- 需要控制「**N 個資源**」或「**執行順序**」→ **counting semaphore**。
- 想讓**語言或編譯器**幫忙保證互斥、減少人為錯誤 → **monitor**。

---

## 重點整理

### 本章的工具一覽 ⭐

| 層次 | 工具 | 互斥 | Progress | Bounded waiting | Busy waiting？ | 備註 |
|---|---|---|---|---|---|---|
| 軟體 | **Peterson's solution** | ✅ | ✅ | ✅ | 是 | 只限 **2 個 process**；現代架構需加 **memory barrier** |
| 硬體 | **`test_and_set()` 鎖** | ✅ | ✅ | ❌ | 是 | 原子指令 |
| 硬體 | **`compare_and_swap()` 鎖** | ✅ | ✅ | ❌ | 是 | 原子指令 |
| 硬體 | **CAS ＋ `waiting[]` 陣列** | ✅ | ✅ | ✅ | 是 | 循環掃描，最多等 n − 1 輪 |
| 硬體 | **Atomic variable** | — | — | — | — | 只保護**單一變數**的更新 |
| OS | **Mutex lock（spinlock）** | ✅ | ✅ | 視實作 | 是 | 適合**多核心＋短 CS** |
| OS | **Semaphore（blocking）** | ✅ | ✅ | ✅（FIFO queue） | 否（只在 wait/signal 本身） | binary／counting；也能控制順序 |
| 語言 | **Monitor** | ✅（自動） | ✅ | 視實作 | — | 搭配 condition variable |

### 一定要會的程式碼

| 主題 | 關鍵行 |
|---|---|
| Peterson | `flag[i] = true; turn = j; while (flag[j] && turn == j);` |
| `test_and_set` 鎖 | `while (test_and_set(&lock)); … lock = FALSE;` |
| CAS 鎖 | `while (compare_and_swap(&lock, 0, 1) != 0); … lock = 0;` |
| Semaphore 互斥 | `wait(mutex); … signal(mutex);`，`mutex = 1` |
| Semaphore 排順序 | P1：`S1; signal(synch);`　P2：`wait(synch); S2;`，`synch = 0` |
| Blocking `wait` | `value--; if (value < 0) { 加入 list; sleep(); }` |
| Blocking `signal` | `value++; if (value <= 0) { 從 list 移出 P; wakeup(P); }` |

### 必背結論

1. **Race condition**：結果取決於存取的順序。原因是 `counter++` 這類操作**不是原子的**（讀 → 算 → 寫回）。
2. **Critical-section 解法三條件**：**mutual exclusion、progress、bounded waiting**（且不能假設 process 的相對速度）。
3. **Preemptive kernel** 反應快、適合 real-time，但要小心 race condition；**nonpreemptive kernel** 在單處理器上 kernel 資料基本沒有 race condition。
4. **Peterson's solution** 滿足三條件，但只限兩個 process，且在**會 reorder 指令**的現代架構上要加 **memory barrier**。
5. 單純的 `test_and_set()`／`compare_and_swap()` 鎖**不滿足 bounded waiting**。
6. **Spinlock** 不需 context switch，適合**多處理器＋短 CS**；**不適合單處理器**（能解鎖的人沒 CPU 可跑）。
7. **Blocking semaphore** 的 value 為負時，**絕對值 = 等待的 process 數**；waiting queue 用 **FIFO** 保證 bounded waiting。
8. Semaphore 初始值：**1 → 互斥、0 → 排順序、n → n 個資源**。
9. **Monitor** 自動保證一次只有一個 process 在裡面；**condition 的 `signal()` 沒人等就沒效果**（跟 semaphore 不同）。
10. **Priority inversion**：L 持有 H 要的鎖，M 搶占 L，害 H 等更久 → 用 **priority inheritance** 解。

---

## 容易混淆的觀念對照

| 比較 | A | B |
|---|---|---|
| **Concurrent vs. Parallel** | 多個 process **交錯**使用 CPU（看起來同時） | 多個 CPU 上**真的同時**執行 |
| **Race condition vs. Deadlock** | 結果**錯誤**（取決於執行順序） | 大家都**卡住**不動 |
| **Progress vs. Bounded waiting** | **整體**不能卡住：有空位又有人要進，就要讓人進 | **個別** process 不能一直被插隊（有上限） |
| **Preemptive vs. Nonpreemptive kernel** | kernel mode 中可被搶占；反應快、適合 real-time；要處理 race condition | kernel mode 中不被搶占；單處理器上 kernel 資料基本無 race condition |
| **Strongly vs. Weakly ordered memory** | 一個 CPU 的寫入**立刻**被所有 CPU 看到 | **不一定立刻**看到，需要 memory barrier |
| **`test_and_set` vs. `compare_and_swap`** | 一律設成 TRUE，回傳舊值 | 等於 expected 才設成 new_value，回傳舊值 |
| **Spinlock vs. Blocking** | 等待時**空轉**，不需 context switch；適合多核心短 CS | 等待時**睡覺**讓出 CPU；需要 context switch；適合長 CS |
| **Mutex lock vs. Binary semaphore** | 有「擁有者」概念，只有 acquire 的人能 release（💡 補充） | 值 0／1，**任何 process** 都能 signal；也能用來排順序 |
| **Binary vs. Counting semaphore** | 值只有 0、1，初始 1，用於互斥 | 值不受限，初始為資源數，管理多個 instance |
| **Semaphore `signal` vs. Condition `signal`** | S++，**沒人等也會被記住** | 只叫醒一個；**沒人等就沒有效果** |
| **Signal and wait vs. Signal and continue** | 發 signal 的 P **等**，被叫醒的 Q 先執行 | P **繼續**執行，Q 等 P 離開 |
| **Deadlock vs. Priority inversion** | 互相等待，**永遠**無法前進 | 高優先權**等比較久**，但最終會前進（無界時可能等非常久） |
| **Bounded vs. Unbounded priority inversion** | 只等 L 的 CS（有上限） | 中優先權任務一直插進來（無上限） |

---

## 作業（Homework）

**Homework（2 擇 1）**

### 選項一：手寫作業（100%）

- **（75%）課本習題**：**Ex. 6.3、6.4、6.6、6.15、6.17、6.24**（題目請見課本 Chapter 6 習題）
- **（25%）HW**：
  1. 到 **YouTube** 找與 **Ch6 & Ch7** 課程相關的影片。
  2. 附上影片 **URL**。
  3. **說明影片內容**。

### 選項二：製作影片（100%）

1. **至多 2 人一組**。
2. 上傳至 **moodle**。
3. **說明影片內容**。

> 💡 找影片或做影片時可以挑這些主題：race condition 的 `counter++` 示範、Peterson's solution、spinlock vs. blocking semaphore、producer-consumer、priority inversion 與 Mars Pathfinder 事件。

---

## 英中詞彙總表

### A–C

| English | 中文 | 補充 |
|---|---|---|
| abstract data type (ADT) | 抽象資料型別 | monitor 是一種 ADT |
| acquire | 取得 | 取得鎖 |
| alternate | 交替、輪流 | |
| atomic | 原子的、不可分割的 | 要嘛全做完，要嘛沒做 |
| atomic instruction | 原子指令 | 不可中斷的硬體指令 |
| atomic variable | 原子變數 | 對基本型別提供原子操作 |
| binary semaphore | 二元號誌 | 值只有 0、1 |
| blocking semaphore | 阻塞式號誌 | 等待時睡覺，不 busy wait |
| bounded buffer | 有界緩衝區 | |
| bounded waiting | 有限等待 | CS 解法三條件之一 |
| buffer | 緩衝區 | |
| busy waiting | 忙碌等待 | 在迴圈中空轉 |
| compare_and_swap() | 比較並交換 | CAS，原子指令 |
| compiler | 編譯器 | 可能 reorder 指令 |
| concurrent execution | 並行執行 | 交錯執行 |
| condition variable | 條件變數 | x.wait()、x.signal() |
| conditional-wait construct | 條件等待結構 | x.wait(c) |
| consumer | 消費者 | |
| context switch | 內容切換 | |
| contention | 競爭、爭用 | 資源競爭 |
| cooperating process | 合作行程 | 會互相影響 |
| coordination | 協調 | |
| counter | 計數器 | |
| counting semaphore | 計數號誌 | 值不受限 |
| critical region | 臨界區域 | 同 critical section |
| critical section (CS) | 臨界區 | 存取共享資料的程式碼 |
| critical-section problem | 臨界區問題 | |

### D–L

| English | 中文 | 補充 |
|---|---|---|
| data inconsistency | 資料不一致 | |
| deadlock | 死結 | 詳見第 8 章 |
| disable interrupts | 關閉中斷 | 單處理器的同步方法 |
| entry queue | 進入佇列 | 等著進 monitor |
| entry section | 進入區 | 請求進入 CS |
| exit section | 離開區 | |
| FIFO queue | 先進先出佇列 | 保證 bounded waiting |
| flag | 旗標 | Peterson 的 flag[2] |
| hardware instruction | 硬體指令 | |
| high-level language construct | 高階語言結構 | 如 monitor |
| inaccessible | 難以使用的 | |
| increment | 遞增 | |
| independent process | 獨立行程 | 不共享資料 |
| indefinite waiting | 無限期等待 | liveness failure |
| indivisible | 不可分割的 | |
| initialization code | 初始化程式碼 | monitor 中 |
| instruction reordering | 指令重新排序 | 現代 CPU／編譯器的最佳化 |
| interleave | 交錯 | |
| kernel mode | 核心模式 | |
| liveness | 活性、活躍性 | 確保 process 持續前進 |
| liveness failure | 活性失敗 | |
| lock | 鎖 | |
| logical address space | 邏輯位址空間 | |

### M–P

| English | 中文 | 補充 |
|---|---|---|
| magnitude | 大小、絕對值 | 負的 semaphore 值的絕對值 |
| memory barrier | 記憶體屏障 | 又稱 memory fence |
| memory fence (mfence) | 記憶體柵欄 | 同 memory barrier |
| memory model | 記憶體模型 | |
| message passing | 訊息傳遞 | |
| monitor | 監視器 | 高階同步結構 |
| multicore | 多核心 | |
| multiprocessor | 多處理器 | |
| mutex lock | 互斥鎖 | mutual exclusion |
| mutual exclusion | 互斥 | CS 解法三條件之一 |
| mutually exclusive | 互斥的 | |
| next_available_pid | 下一個可用 pid | fork() 的 race condition 例子 |
| nonpreemptive kernel | 不可搶占式核心 | |
| P operation | P 操作 | wait，荷蘭文 proberen |
| paradigm | 典範、範例 | |
| Peterson's solution | Peterson 解法 | 兩個 process 的軟體解 |
| preemptive kernel | 可搶占式核心 | 反應快、適合 real-time |
| priority inheritance protocol | 優先權繼承協定 | 解 priority inversion |
| priority inversion | 優先權反轉 | |
| priority number | 優先序號 | 越小越優先 |
| process synchronization | 行程同步 | |
| producer | 生產者 | |
| producer-consumer problem | 生產者－消費者問題 | |
| progress | 進行、進展 | CS 解法三條件之一 |
| propagate | 傳播 | 讓修改對其他 CPU 可見 |
| protocol | 協定 | |

### R–Z

| English | 中文 | 補充 |
|---|---|---|
| race condition | 競爭情況 | 結果取決於存取順序 |
| ready queue | 就緒佇列 | |
| real-time programming | 即時程式設計 | |
| register | 暫存器 | |
| release | 釋放 | 釋放鎖 |
| remainder section | 剩餘區 | |
| reorder | 重新排序 | |
| resource contention | 資源競爭 | |
| responsive | 反應快的 | |
| schematic view | 示意圖 | |
| semaphore | 號誌 | 整數變數＋wait／signal |
| shared data | 共享資料 | |
| shared memory | 共享記憶體 | |
| signal() | 發出信號 | V 操作 |
| signal and continue | 發出信號後繼續 | |
| signal and wait | 發出信號後等待 | |
| sleep() | 睡眠 | 暫停呼叫者 |
| spinlock | 自旋鎖 | busy waiting 的 mutex |
| starvation | 飢餓 | 一直輪不到 |
| strongly ordered | 強排序 | 寫入立刻可見 |
| synchronization | 同步 | |
| tailor-made | 特製的 | |
| test_and_set() | 測試並設定 | 原子指令 |
| time-sharing system | 分時系統 | |
| timing error | 時序錯誤 | semaphore 用錯 |
| uncooperative | 不合作的 | |
| uniprocessor | 單處理器 | |
| unbounded priority inversion | 無界優先權反轉 | |
| V operation | V 操作 | signal，荷蘭文 verhogen |
| wait() | 等待 | P 操作 |
| waiting queue | 等待佇列 | |
| waiting state | 等待狀態 | |
| wakeup() | 喚醒 | 從 waitQ 移到 readyQ |
| weakly ordered | 弱排序 | 寫入不一定立刻可見 |
