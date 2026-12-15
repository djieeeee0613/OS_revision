# 作業系統 Chapter 10：Virtual Memory（虛擬記憶體）筆記

> **教材**：*Operating System Concepts*, 10th ed.（Silberschatz, Galvin, Gagne）
> **投影片**：Mei-Ling Chiang 教授，暨南大學資管系（2026/12/15，共 117 頁）
> **筆記說明**：
> - 英文專有名詞第一次出現時以「**English（中文）**」標示，文末有完整詞彙表。
> - 標示「📌 投影片例子」者出自投影片；標示「💡 補充例子」或「💡 補充」者是為了幫助理解另外加的比喻、說明或計算練習，不在投影片內。
> - 標示「⚠️」者是投影片中疑似筆誤或需要留意的地方。
> - 投影片 PDF 中的部分符號（≤、→、×、Δ、Σ）沒有被抽出文字，本筆記依投影片圖片補上。
> - **本章只考到 10.4.4**（10.1 Background、10.2 Demand Paging、10.3 Copy-on-Write、10.4.1–10.4.4 Basic／FIFO／OPT／LRU）。最常考的是：**demand paging 的 EAT 計算**、**FIFO／OPT／LRU 的 page fault 追蹤**、**Belady's anomaly**。10.4.5 以後（second-chance、frame 配置、thrashing 等）不在期末範圍。頁面置換的追蹤表都用程式重新模擬驗證過。

---

## 目錄

- [0. 本章要回答的問題](#0-本章要回答的問題)
- [10.1 背景](#101-背景-background)
- [10.2 Demand Paging](#102-demand-paging需求分頁)
- [10.3 Copy-on-Write](#103-copy-on-write寫入時複製)
- [10.4 Page Replacement](#104-page-replacement頁面置換)
- [10.5 Allocation of Frames](#105-allocation-of-frames頁框配置)
- [10.6 Thrashing](#106-thrashing猛移現象輾轉現象)
- [10.7 Memory Compression](#107-memory-compression記憶體壓縮)
- [10.8 Allocating Kernel Memory](#108-allocating-kernel-memory核心記憶體配置)
- [10.9 Other Considerations](#109-other-considerations其他考量)
- [10.10 Operating-System Examples](#1010-operating-system-examples作業系統實例)
- [計算與追蹤題整理](#計算與追蹤題整理)
- [重點整理](#重點整理)
- [容易混淆的觀念對照](#容易混淆的觀念對照)
- [作業（Homework）](#作業homework)
- [英中詞彙總表](#英中詞彙總表)

---

## 0. 本章要回答的問題

| 問題 | 中文 | 對應章節 |
|---|---|---|
| Why don't we need the whole program in memory? | 為什麼程式不必整個放進記憶體？ | 10.1 |
| How does **demand paging** work, and what does a **page fault** cost? | **需求分頁**怎麼運作？**分頁錯誤**要付出多少代價？ | 10.2 |
| How does **copy-on-write** make `fork()` faster? | **寫入時複製**怎麼讓 `fork()` 變快？ | 10.3 |
| When memory is full, which page do we throw out? | 記憶體滿了，要把哪一頁換出去？ | 10.4 |
| How many frames does each process get? | 每個 process 分到幾個 frame？ | 10.5 |
| What is **thrashing** and how do we stop it? | 什麼是**猛移現象**？怎麼避免？ | 10.6 |
| How does the kernel allocate its own memory? | Kernel 自己的記憶體怎麼配置？ | 10.8 |

**本章大綱**：10.1 Background → 10.2 Demand Paging → 10.3 Copy-on-Write → 10.4 Page Replacement → 10.5 Allocation of Frames → 10.6 Thrashing → 10.7 Memory Compression → 10.8 Allocating Kernel Memory → 10.9 Other Considerations → 10.10 Operating-System Examples

> 💡 補充：第 9 章的前提是「**整個 process 都要在記憶體裡**才能執行」；第 10 章拿掉這個前提——**只要正在用的那幾頁在記憶體就好**，其他頁放在磁碟上，用到才載入。這就是 virtual memory。
> 一句話串起本章：**只載入需要的頁（demand paging）→ 用到不在記憶體的頁會 page fault → 記憶體滿了就要選一頁換出去（page replacement）→ 分給 process 的 frame 太少會一直 page fault（thrashing）→ 用 working set 或 PFF 決定該給多少 frame。**

---

## 10.1 背景 (Background)

### 很多時候不需要整個程式 ⭐

📌 投影片列出幾種情況：
- **處理不尋常錯誤的程式碼**幾乎從來不會執行。
- **陣列、串列、表格**常常被配置比實際需要更多的記憶體。
- 程式的**某些選項和功能**很少被用到。
- **即使整個程式都需要，也不是同一時間都需要。**

> 💡 補充例子：一個文書處理軟體有「合併列印」「巨集編輯器」「方程式編輯器」等上百個功能，你打一份報告可能只用到打字和存檔。如果開啟時要把整個程式都載入記憶體，既慢又浪費。

### 只載入一部分程式就能執行的好處 ⭐⭐

| 好處 | 說明 |
|---|---|
| **非常大的 virtual address space** | 程式**不受實體記憶體大小的限制**，可以寫比 RAM 還大的程式 |
| **更高的 multiprogramming degree（多元程式度）** | 每個 process 佔的實體記憶體少，可以同時放更多 process → **提高 CPU 使用率和 throughput** |
| **程式跑得更快** | 載入或 swap 需要的 **I/O 比較少** |

### Virtual Memory（虛擬記憶體）⭐⭐⭐

- **Virtual memory 是一種技術，允許「沒有完全在記憶體中」的 process 執行。**
- Virtual memory = **把使用者的邏輯記憶體（logical memory）和實體記憶體（physical memory）分開**：
  - 執行時**只需要部分程式在記憶體中**。
  - 因此 **logical address space 可以比 physical address space 大很多**。
  - 讓 process 能**容易地共享檔案**、實作 **shared memory**。
  - 讓 **process 的建立更有效率**（**copy-on-write**，10.3）。
- Virtual memory 可以透過 **demand paging（需求分頁）** 實作。

> 📌 投影片：**Virtual Memory That is Larger Than Physical Memory（Fig. 10.1）**
> 左邊是很大的 **virtual memory**（page 0 … page v），經過 **memory map**（page table）對應到較小的 **physical memory**；不在實體記憶體中的頁放在 **backing store**（磁碟）上。

### Virtual Address Space（虛擬位址空間）

- **Virtual address space**：process 在記憶體中如何存放的**邏輯（虛擬）觀點**。
  - 通常這個觀點是：process 從某個邏輯位址（例如**位址 0**）開始，**存在連續的記憶體中**。
  - 但實際分配給 process 的**實體 frame 可能不連續**。
  - 由 **MMU** 負責把邏輯頁對應到記憶體中的實體 frame。

> 📌 投影片：**Virtual address space of a process in memory（Fig. 10.2）**
> 由下往上：**code → data → heap**（往上長）……中間一大塊空白……**stack**（往下長）在最上方（max）。
> heap 和 stack 中間的空白區域**只有在真的長進去時才需要實體 frame**——這種有空洞的位址空間叫 **sparse address space（稀疏位址空間）**。

> 📌 投影片：**Shared Library Using Virtual Memory（Fig. 10.3）**
> 兩個 process 的虛擬位址空間各有一段 **shared library**，兩者都對應到實體記憶體中**同一組 shared pages**。系統函式庫只放一份，每個 process 卻都以為它在自己的位址空間裡。

---

## 10.2 Demand Paging（需求分頁）

### 概念 ⭐⭐⭐

- 使用 **demand-paged virtual memory** 時，**頁只有在程式執行中「被需要（demanded）」時才載入**；**從來沒被存取的頁就永遠不會被載入**實體記憶體。
- 類似**有 swapping 的 paging 系統**（第 9 章 9.5）。
- 不是把整個 process swap 進記憶體，而是用 **lazy swapper（懶惰的置換程式）**：
  - **Lazy swapper 除非某一頁會被需要，否則絕不把它換進記憶體。**
- 正確的名稱是 **pager**（而不是 swapper）——因為 swapper 處理的是**整個 process**，pager 處理的是**個別的 page**。

> 📌 投影片：**A Paging System With Swapping**——把分頁過的記憶體傳送到連續的磁碟空間：Program A 的頁被 **swap out**、Program B 的頁被 **swap in**，磁碟上的空間編號 0–23。

> 💡 補充例子：**吃到飽餐廳的「現點現做」**——不是一開始就把所有菜端上桌（整個程式載入），而是你點哪道才做哪道（用到哪頁才載入）。沒點的菜永遠不會做。

### 10.2.1 Basic Concepts（基本概念）⭐⭐

**只有在需要時才把頁帶進記憶體**的好處：
- **Less I/O needed**（I/O 比較少）
- **Less memory needed**（需要的記憶體比較少）
- **Faster response**（回應比較快）
- **More users**（可以服務更多使用者）

**頁被需要 → 引用（reference）它：**
- **invalid reference（不合法的引用）→ abort（中止）**
- **not-in-memory（不在記憶體中）→ 把它帶進記憶體**

#### 硬體支援：valid-invalid bit ⭐⭐

- **page table 的每個 entry 都附帶一個 valid-invalid bit**：
  - **1（valid）→ 合法、而且在記憶體中（legal, in-memory）**
  - **0（invalid）→ 不在記憶體中（not-in-memory）**（或根本不合法）
- 位址轉換時，如果 page table entry 的 valid-invalid bit 是 **0 → page fault**。

> ⭐ 注意：第 9 章的 invalid 只代表「**不合法**」；第 10 章的 invalid 多了一個意思——「**合法但目前不在記憶體中**」。所以 page fault 發生時，OS 要再查一張表才知道是哪一種。

> 📌 投影片例子：**Page table when some pages are not in main memory（Fig. 10.4）**
>
> Logical memory 有 8 頁：A、B、C、D、E、F、G、H。
>
> | Page | 內容 | frame | valid-invalid |
> |---|---|---|---|
> | 0 | A | 4 | **v** |
> | 1 | B | — | i |
> | 2 | C | 6 | **v** |
> | 3 | D | — | i |
> | 4 | E | — | i |
> | 5 | F | 9 | **v** |
> | 6 | G | — | i |
> | 7 | H | — | i |
>
> 只有 A、C、F 在實體記憶體（frame 4、6、9）；所有 8 頁都存在 **backing store（磁碟）** 上。存取 B、D、E、G、H 時會 page fault。

### Page Fault（分頁錯誤）⭐⭐⭐

- 存取一個**被標記為 invalid 的頁**會造成 **page-fault trap**。
  - **OS（page fault handler）** 把需要的頁讀進記憶體，然後**重新執行被 trap 中斷的那個指令**，就好像這一頁一直都在記憶體中一樣。
- **Pure demand paging（純需求分頁）**：**在一頁被需要之前，絕不把它帶進記憶體**。
  - 極端情況：process 開始執行時**一頁都沒有**，第一個指令就 page fault。

> 💡 補充：雖然 page fault 叫做「錯誤（fault）」，但它**不是程式寫錯**，而是 demand paging 的正常運作方式——就是「這頁還沒載入，請 OS 去拿」的訊號。

#### Handling a Page Fault（處理分頁錯誤）⭐⭐⭐

📌 投影片步驟：
1. 第一次引用某一頁時會 **trap 到 OS → page fault**。
2. OS **查另一張表**（通常存在 PCB 中）來決定：
   - **Invalid reference（不合法的引用）→ abort**
   - **Just not in memory（只是不在記憶體中）→ 繼續**
3. **取得一個空的 frame**（從 free-frame list）。
4. **把需要的頁讀進這個 frame**（排程一次磁碟讀取）。
5. **重設表格**，**valid bit = 1**。
6. **重新執行（restart）造成 fault 的那個指令**。

> 📌 投影片：**Handling a Page Fault（Fig. 10.5）**
> ```
> ① reference：程式執行 load M，查 page table 發現是 i
> ② trap：trap 到 OS
> ③ page is on backing store：OS 確認這頁在磁碟上
> ④ bring in missing page：把頁從 backing store 讀進一個 free frame
> ⑤ reset page table：更新 page table，改成 v
> ⑥ restart instruction：重新執行 load M
> ```

> 💡 補充：步驟 4 的磁碟讀取很慢（毫秒等級），這段時間 CPU 會被**排程給其他 process**（這個 process 進入 waiting 狀態），讀完時產生中斷，這個 process 再回到 ready queue。

#### Demand Paging 需要的硬體 ⭐

- **Page table**：能把 entry 標記為 invalid。
- **Secondary memory（次要記憶體）**：一個**高速磁碟或 NVM 裝置**，存放不在主記憶體中的頁——稱為 **swap device（置換裝置）**，那塊空間叫 **swap space（置換空間）**。
- 還必須加上**額外的架構限制**：
  - 最關鍵的一個：**page fault 之後必須能重新執行任何指令（restart any instruction）**。

#### Restarting Instruction After Page Fault ⭐

> 📌 投影片例子：**C ← A + B**
> 1. Fetch and decode the instruction（ADD）
> 2. Fetch A
> 3. Fetch B
> 4. ADD A and B
> 5. Store the sum in C（**page fault!**）
>
> 如果在第 5 步存 C 時發生 page fault（C 所在的頁不在記憶體），OS 把頁載進來後，要**從第 1 步重新開始**（restart）：重新抓指令、重新抓 A 和 B、重新加。
> 浪費了一點工作，但結果是正確的。

> 💡 補充：比較麻煩的是**一個指令會修改好幾個位置**的情況，例如 IBM 370 的 MVC（搬移最多 256 bytes，來源和目的地可能重疊、跨頁）。如果搬到一半發生 page fault，來源可能已經被改掉，重新執行就會出錯。解法：執行前先存取兩端確認頁都在記憶體；或用暫存器記住被覆蓋的舊值，fault 時還原。

#### 沒有 free frame 怎麼辦？

- **Page replacement（頁面置換）**：在記憶體中找一個**沒在真正使用的頁**，把它換出去。
  - 需要一個**演算法**（algorithm）
  - **效能**：希望演算法造成的 **page fault 次數最少**
- **同一頁可能被帶進記憶體好幾次**（換出去之後又被用到）。
- 詳見 **10.4**。

### 10.2.2 Free-Frame List（空頁框串列）

> 📌 投影片：
> ```
> head → 7 → 97 → 15 → 126 → … → 75
> ```
> OS 維護一個 **free-frame list**（空 frame 的串列），page fault 時從這裡拿 frame。

> 💡 補充：
> - 系統啟動時，所有可用的記憶體都放進 free-frame list。
> - OS 通常用 **zero-fill-on-demand（需要時填零）** 的方式配置 frame：把 frame 交給 process 前，**先把內容清成 0**，避免新 process 看到上一個 process 留下的資料（安全性）。
> - free-frame list 短到某個程度時，OS 就要開始回收頁（見 10.5.3 的 reclaiming pages）。

### 10.2.3 Performance of Demand Paging（需求分頁的效能）⭐⭐⭐

**時間單位**：
| 單位 | 數值 |
|---|---|
| ns（nanosecond，奈秒） | 10⁻⁹ 秒 |
| μs（microsecond，微秒） | 10⁻⁶ 秒 |
| ms（millisecond，毫秒） | 10⁻³ 秒 |

- **Memory access time（ma，記憶體存取時間）**：大約 **10 到 200 ns**。
- **Page-fault service time（分頁錯誤服務時間）**：總共大約 **8 ms**，三個主要部分：
  1. **Service the page-fault interrupt**（處理 page-fault 中斷）
  2. **Read in the page**（讀入那一頁）——**最花時間**
  3. **Restart the process**（重新啟動 process）

> 💡 補充：8 ms = 8,000,000 ns，是 200 ns 的 **40,000 倍**。這個差距大到只要有很少的 page fault，平均存取時間就會暴增。

#### Effective Access Time（EAT）for a demand-paged memory ⭐⭐⭐

- **Page fault rate（分頁錯誤率）p**：**0 ≤ p ≤ 1.0**
  - **p = 0**：沒有 page fault
  - **p = 1**：每一次引用都是 page fault

**EAT = (1 − p) × ma ＋ p × page fault time**

- EAT **和 page-fault rate p 成正比**。

#### 📌 投影片例子：Demand Paging Example ⭐⭐⭐

假設：
- **Memory access time = 200 ns**
- **Page fault service time = 8 ms = 8 × 10⁶ ns**

```
EAT = (1 − p) × ma + p × page fault time
    = (1 − p) × 200 + p × 8,000,000
    = 200 − 200p + 8,000,000p
    = 200 + 7,999,800 × p   (ns)
```

**如果要求效能下降少於 10%**：
```
220 > 200 + 7,999,800 × p
 20 > 7,999,800 × p
  p < 0.0000025
```
也就是 **每 400,000 次記憶體存取最多只能有 1 次 page fault**。

> 💡 補充例子：如果 **p = 1/1000**（每 1000 次存取一次 page fault）：
> EAT = 200 + 7,999,800 × 0.001 = 200 + 7,999.8 ≈ **8,199.8 ns ≈ 8.2 μs**
> 比 200 ns 慢了 **41 倍**！這就是為什麼 page fault rate 必須非常非常低。

> 💡 補充：**注意單位要統一**！ma 是 ns、page fault time 是 ms，一定要先換算成同一單位（8 ms = 8 × 10⁶ ns）再代公式，這是最常見的計算錯誤。

---

## 10.3 Copy-on-Write（寫入時複製）

### 概念 ⭐⭐⭐

- **傳統的 `fork()`**：為 child **複製一份 parent 的位址空間**，把屬於 parent 的頁全部複製一份。
- **Copy-on-Write（COW）**：讓 parent 和 child process **一開始共享記憶體中相同的頁**。
  - **只有當其中一個 process 修改某個共享頁時，才複製那一頁。**
- COW 讓**建立 process 更有效率**，因為**只有被修改的頁才會被複製**。
- 常用於 **Windows XP、Linux、Solaris**。

> 📌 投影片：**Before process 1 modifies page C（Fig. 10.7）**
> process 1 和 process 2 的 page table 都指向實體記憶體中同一組頁：page A、page B、page C。
>
> 📌 投影片：**After process 1 modifies page C（Fig. 10.8）**
> process 1 要寫 page C → OS 複製一份 **Copy of page C**，process 1 的 page table 改指向這份拷貝；process 2 仍然指向原本的 page C。page A、page B 仍然共享。

> 💡 補充：
> - 被共享的 COW 頁會被標成**唯讀**；任何一方要寫入時會觸發保護錯誤（trap），OS 才在這時候複製。
> - 為什麼 COW 很划算？因為 `fork()` 之後 child **通常馬上呼叫 `exec()`** 載入新程式，原本複製的位址空間全部丟掉。用 COW 的話，exec 之前幾乎什麼都不用複製。
> - **vfork()**（virtual memory fork）：更極端的做法，child **直接使用 parent 的位址空間**（不是 COW，parent 會被暫停），適合 child 馬上 exec 的情況。

> 💡 補充例子：**共用筆記本**——兄弟倆共用一本筆記（共享頁）。只要都只是看，就一本就好；哥哥要在某一頁寫字時，才把那一頁影印一份給他寫（copy on write），其他頁仍然共用。

### 📌 投影片例子：fork() 在 UNIX 中建立 process

```c
pid = fork();
if (pid == 0)
    execve("a");     // child：載入新程式 a
else
    wait();          // parent：等 child 結束
```
- 執行 `fork()` 後，OS 中有 **PCB1（parent）** 和 **PCB2（child）**，各自有自己的 `pc, sp, …`。
- CPU 排程時，各自的 `pc, sp, …, base, limit` 會被載入 CPU。
- parent（process 1）與 child（process 2）是**兩個獨立的 process**，有各自的位址空間。

### 📌 投影片例子：Linux 的 clone() 建立 thread

```c
int sum;
main() {
    sum = 5;
    clone(runner, …);
    …
}
runner() {
    sum = 3;
    …
}
```
- Linux 中 **thread 是一種 lightweight process（輕量級行程）**，用 **`clone()`** 建立。
- 用 clone() 建立的 thread **和建立它的 process 共享同一個位址空間**——所以 `runner()` 把 `sum` 改成 3，main 也看得到。
- 兩者各有自己的 PCB（`pc, sp, …`），可以被排程到不同 CPU 上。

### 📌 投影片：Linux Process's Virtual Memory

Linux 用這些資料結構描述一個 process 的虛擬記憶體：
```
task_struct ─ mm ─► mm_struct
                     ├─ count
                     ├─ pgd       → page global directory（page table 的根）
                     ├─ mmap  ──► vm_area_struct（data 區域）
                     └─ mmap_rb     ├─ vm_start, vm_end, vm_flags
                                    ├─ vm_file, vm_ops（open(), close(), nopage(), populate()）
                                    └─ vm_next ──► vm_area_struct（code 區域）
```
- 每個 **vm_area_struct** 描述位址空間中的一段連續區域（例如 code 區、data 區）。

### 📌 投影片：建立 process 的三種方式比較（第 33–37 頁）

| 方式 | page table | mm_struct | 實體頁 |
|---|---|---|---|
| **一般 fork（完整複製）** | 各自一份 | 各自一份 | **全部複製一份**給 child |
| **fork() with copy_on_write** | 各自一份 | 各自一份 | **一開始共享**，有人寫入時才複製那一頁 |
| **clone()（lightweight process）** | **共用同一份** | **共用同一個 mm** | **完全共享**（parent & child 指向同一個位址空間） |

> 📌 投影片圖示：fork with COW 時，Process X（parent）和 Process Y（child）的 page table 中，VPFN0–VPFN7 都指向**同一組 PFN**；clone() 時，parent 和 child 的 task_struct 都指向**同一個 mm_struct**，直接共用 Process X 的 page table。

---

## 10.4 Page Replacement（頁面置換）

### 沒有 free frame 時 OS 可以怎麼做？⭐

free-frame list 上沒有空 frame 時，OS 可以：
1. **終止（terminate）使用者 process**——不好，使用者不該察覺到 paging。
2. **把一個 process 整個 swap out**，釋放它所有的 frame，**降低 multiprogramming 的程度**。
3. **找一個目前沒在用的 frame，把它釋放** → **page replacement（頁面置換）**（最常用）。

> 📌 投影片：**Need for Page Replacement（Fig. 10.9）**
> 使用者 1 的程式要 load M，使用者 2 的程式要 load D，但兩個都 page fault，而實體記憶體已經滿了（沒有 free frame）→ 需要選一個頁換出去。

本節：
- 10.4.1 Basic Page Replacement
- 10.4.2 FIFO Page Replacement
- 10.4.3 Optimal Page Replacement
- 10.4.4 LRU Page Replacement
- 10.4.5 LRU-Approximation Page Replacement
- 10.4.6 Counting-Based Page Replacement
- 10.4.7 Page-Buffering Algorithms
- 10.4.8 Applications and Page Replacement

### 10.4.1 Basic Page Replacement（基本頁面置換）⭐⭐⭐

📌 投影片步驟（加入置換的 page-fault 處理）：
1. **找到需要的頁在磁碟上的位置。**
2. **找一個空的 frame：**
   - 有空的 frame → 直接用。
   - 沒有空的 frame → 用 **page-replacement algorithm** 選一個 **victim frame（犧牲頁框）**。
   - 把 victim frame **寫回磁碟**；相應地**修改 page table 和 frame table**。
3. **把需要的頁讀進剛空出來的 frame**；修改 page table 和 frame table。
4. **重新啟動使用者 process。**

> 📌 投影片：**Page Replacement（Fig. 10.10）**
> ```
> ① swap out victim page：把 victim 頁寫到磁碟
> ② change to invalid：victim 在 page table 中改成 i
> ③ swap desired page in：把需要的頁讀進 frame f
> ④ reset page table for new page：新頁的 entry 設成 (f, v)
> ```

#### Modify（Dirty）Bit ⭐⭐

**有 victim 要寫回時，一次 page fault 要兩次頁面傳輸**（一次寫出、一次讀入），時間加倍。為了減少 page fault 的服務時間：
- **唯讀的頁**需要時可以直接**丟掉（discard）**（磁碟上本來就有一樣的內容）。
- **只有被修改過的（dirty）頁才需要寫回 swap space** → 檢查 **modify（dirty）bit**。

> 💡 補充：硬體在頁被**寫入**時自動把該頁的 modify bit 設成 1。選 victim 時，如果 modify bit = 0，代表頁的內容和磁碟上一樣，**不用寫回**，直接覆蓋就好，省下一次磁碟寫入。

**其他重點**：
- **Page-fault service routine（分頁錯誤服務程序）應該包含 page replacement。**
- **Page replacement 完成了 logical memory 與 physical memory 的分離**——可以在較小的實體記憶體上提供很大的虛擬記憶體。

#### 實作 demand paging 需要兩個演算法 ⭐⭐

| 演算法 | 決定什麼 |
|---|---|
| **Frame-allocation algorithm（頁框配置演算法）** | **每個 process 分配幾個 frame**（10.5） |
| **Page-replacement algorithm（頁面置換演算法）** | **要置換哪些 frame**（10.4） |

### Page-Replacement Algorithms（頁面置換演算法）⭐⭐⭐

- 目標：**page-fault rate 最低**的那一個。
- **怎麼評估一個演算法**：
  - 拿一串特定的**記憶體引用（memory references）** 來跑，
  - **計算 page fault 的次數**。
- **Reference string（參考字串）**：
  - 記憶體引用的序列；
  - **只考慮 page number**，不看整個位址；
  - **緊接在同一頁之後的引用不算**（一定不會 page fault）。

#### 📌 投影片例子：Reference String Example ⭐⭐

記錄到的位址序列：
```
0100, 0432, 0101, 0612, 0102, 0103, 0104, 0611, 0102, 0103,
0601, 0102, 0104, 0609, 0100, 0105
```
**page size = 100** → page number = 位址 ÷ 100（取商）：

| 位址 | 0100 | 0432 | 0101 | 0612 | 0102 | 0103 | 0104 | 0611 | 0102 | 0103 | 0601 | 0102 | 0104 | 0609 | 0100 | 0105 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| page | 1 | 4 | 1 | 6 | 1 | ~~1~~ | ~~1~~ | 6 | 1 | ~~1~~ | 6 | 1 | ~~1~~ | 6 | 1 | ~~1~~ |

劃掉的是**緊接在同一頁之後**的引用，不列入。
→ **reference string = 1, 4, 1, 6, 1, 6, 1, 6, 1, 6, 1**

#### Page Faults vs. Number of Frames（Fig. 10.11）⭐

- 示範用的 reference string（**3 個 frame**）：
  ```
  7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1
  ```
- 一般而言，**frame 越多，page fault 越少**（曲線往右下降）。
- 但有例外：**Belady's anomaly**（見 10.4.2）。

> 💡 補充：下面的追蹤表中，**每一欄是一次引用**；只有發生 page fault 的欄位才寫出當時 frame 的內容（跟投影片一樣），**空白欄 = hit（頁已在記憶體中）**；「✱」表示這次 page fault。前面幾次把空 frame 填滿也算 page fault（**compulsory miss，強制性錯誤**）。

### 10.4.2 FIFO Page Replacement ⭐⭐⭐

- 記錄每一頁**被帶進記憶體的時間**。
- **選擇最舊的頁（oldest page）換出去。**
- 可以用一個 **FIFO queue** 存放記憶體中所有的頁：換出 queue 頭的頁，新頁加到 queue 尾。

#### 📌 投影片例子：FIFO（3 個 frame）⭐⭐⭐

| 參考 | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frame 0 | 7 | 7 | 7 | 2 |  | 2 | 2 | 4 | 4 | 4 | 0 |  |  | 0 | 0 |  |  | 7 | 7 | 7 |
| frame 1 |  | 0 | 0 | 0 |  | 3 | 3 | 3 | 2 | 2 | 2 |  |  | 1 | 1 |  |  | 1 | 0 | 0 |
| frame 2 |  |  | 1 | 1 |  | 1 | 0 | 0 | 0 | 3 | 3 |  |  | 3 | 2 |  |  | 2 | 2 | 1 |
| fault | ✱ | ✱ | ✱ | ✱ |  | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ |  |  | ✱ | ✱ |  |  | ✱ | ✱ | ✱ |

**Total 15 page faults**

> 💡 補充：逐步看前幾次置換
> - 引用 **2**：frame 是 {7, 0, 1}，最早進來的是 **7** → 換掉 7。
> - 引用 **3**：frame 是 {2, 0, 1}，最早進來的是 **0** → 換掉 0。
> - 引用 **0**：frame 是 {2, 3, 1}，最早進來的是 **1** → 換掉 1。
> - 引用 **4**：frame 是 {2, 3, 0}，最早進來的是 **2** → 換掉 2。
>
> 注意 FIFO 看的是「**進來的時間**」，不管這頁最近有沒有被用。例如第 5 個引用 0 是 hit，但 0 的「進來時間」不會更新。

**FIFO 的優缺點**：
- 優點：**簡單、好實作**。
- 缺點：**效能不一定好**——最舊的頁可能是一直在用的重要頁（例如初始化時載入、之後一直用的變數）；而且會有 **Belady's anomaly**。

#### Belady's Anomaly（Belady 異常）⭐⭐⭐

**Belady's anomaly**：**配置的 frame 數增加，page-fault rate 反而增加**（allocated frames ↑ ⇒ page-fault rate ↑）。

📌 投影片例子：reference string **1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5**（FIFO）
- **4 個 frame ⇒ 10 次 page fault**
- **3 個 frame ⇒ 9 次 page fault**

**3 個 frame（9 次）**：

| 參考 | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frame 0 | 1 | 1 | 1 | 4 | 4 | 4 | 5 |  |  | 5 | 5 |  |
| frame 1 |  | 2 | 2 | 2 | 1 | 1 | 1 |  |  | 3 | 3 |  |
| frame 2 |  |  | 3 | 3 | 3 | 2 | 2 |  |  | 2 | 4 |  |
| fault | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ |  |  | ✱ | ✱ |  |

**4 個 frame（10 次）**：

| 參考 | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frame 0 | 1 | 1 | 1 | 1 |  |  | 5 | 5 | 5 | 5 | 4 | 4 |
| frame 1 |  | 2 | 2 | 2 |  |  | 2 | 1 | 1 | 1 | 1 | 5 |
| frame 2 |  |  | 3 | 3 |  |  | 3 | 3 | 2 | 2 | 2 | 2 |
| frame 3 |  |  |  | 4 |  |  | 4 | 4 | 4 | 3 | 3 | 3 |
| fault | ✱ | ✱ | ✱ | ✱ |  |  | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ |

> 📌 投影片圖示：number of page faults vs. number of frames——1、2 個 frame 時 12 次，3 個 frame 時 9 次，**4 個 frame 時反而升到 10 次**，5 個以上才降下來。

> 💡 補充：同一個字串用 **LRU**：3 個 frame 10 次、4 個 frame 8 次；用 **OPT**：3 個 frame 7 次、4 個 frame 6 次——都**沒有**異常。因為 LRU 和 OPT 是 **stack algorithm**（見 10.4.4）。

### 10.4.3 Optimal Page Replacement（OPT；MIN）⭐⭐⭐

- 在所有演算法中 **page-fault rate 最低**。
- **把「將來最久才會被用到」的頁換掉**（replace the page that will not be used for the longest period of time）。
- 投影片註記：**將來最久才會用到的 page**。

#### 📌 投影片例子：OPT（3 個 frame）⭐⭐⭐

| 參考 | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frame 0 | 7 | 7 | 7 | 2 |  | 2 |  | 2 |  |  | 2 |  |  | 2 |  |  |  | 7 |  |  |
| frame 1 |  | 0 | 0 | 0 |  | 0 |  | 4 |  |  | 0 |  |  | 0 |  |  |  | 0 |  |  |
| frame 2 |  |  | 1 | 1 |  | 3 |  | 3 |  |  | 3 |  |  | 1 |  |  |  | 1 |  |  |
| fault | ✱ | ✱ | ✱ | ✱ |  | ✱ |  | ✱ |  |  | ✱ |  |  | ✱ |  |  |  | ✱ |  |  |

**Total 9 page faults**

> 💡 補充：逐步看置換時怎麼「往後看」
> - 引用 **2**（第 4 個）：frame {7, 0, 1}。往後找：0 在第 5 個、1 在第 14 個、**7 在第 18 個** → 7 最久才用到，換掉 7。
> - 引用 **3**（第 6 個）：frame {2, 0, 1}。往後找：0 在第 7 個、2 在第 9 個、**1 在第 14 個** → 換掉 1。
> - 引用 **4**（第 8 個）：frame {2, 0, 3}。往後找：2 在第 9 個、3 在第 10 個、**0 在第 11 個** → 換掉 0。
> - 如果某頁**以後再也不會用到**，它就是最好的 victim；有好幾頁都不會再用到時，任選一個都可以。

**缺點**：
- **很難實作**，因為需要**知道未來的 reference string**（跟第 5 章 SJF 要知道下一個 CPU burst 一樣的問題）。
- **主要用於比較研究**：當作「最佳情況」的基準，看其他演算法離最佳有多遠。

### 10.4.4 LRU Page Replacement（Least Recently Used）⭐⭐⭐

- **往過去看（looking backward in time）**，而不是像 OPT 往未來看。
- **把「已經最久沒被用到」的頁換掉**（replace the page that has not been used for the longest period of time）。
- 投影片註記：**已經最久沒用到的 page**。

#### 📌 投影片例子：LRU（3 個 frame）⭐⭐⭐

| 參考 | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frame 0 | 7 | 7 | 7 | 2 |  | 2 |  | 4 | 4 | 4 | 0 |  |  | 1 |  | 1 |  | 1 |  |  |
| frame 1 |  | 0 | 0 | 0 |  | 0 |  | 0 | 0 | 3 | 3 |  |  | 3 |  | 0 |  | 0 |  |  |
| frame 2 |  |  | 1 | 1 |  | 3 |  | 3 | 2 | 2 | 2 |  |  | 2 |  | 2 |  | 7 |  |  |
| fault | ✱ | ✱ | ✱ | ✱ |  | ✱ |  | ✱ | ✱ | ✱ | ✱ |  |  | ✱ |  | ✱ |  | ✱ |  |  |

**Total 12 page faults**

> 💡 補充：逐步看怎麼「往前看」
> - 引用 **3**（第 6 個）：frame {2, 0, 1}。往前找最後一次使用：2 在第 4 個、0 在第 5 個、**1 在第 3 個** → 1 最久沒用，換掉 1。
> - 引用 **4**（第 8 個）：frame {2, 0, 3}。最後一次使用：**2 在第 4 個**、3 在第 6 個、0 在第 7 個 → 換掉 2。
> - 跟 FIFO 不同：**hit 也會更新「最近使用時間」**。

> ⭐ **同一個 reference string、3 個 frame 的比較**：**OPT 9 次 < LRU 12 次 < FIFO 15 次**。

#### LRU 的實作 ⭐⭐

- LRU 演算法**可能需要相當多的硬體協助（substantial hardware assistance）**。
- 兩種可行的實作：**Counters（計數器）**、**Stacks（堆疊）**。
- **需要硬體協助**，因為**每一次記憶體引用**都要更新時間欄位或 stack——如果靠軟體（中斷）做，記憶體存取會慢十倍以上。

##### LRU Implementation: Counters（計數器）

- 每個 page table entry 加一個 **time-of-use field（使用時間欄位）**。
- CPU 加一個 **logical clock（邏輯時鐘）或 counter**；**每次記憶體引用時 clock 就加 1**。
- 每次引用某一頁，就**把 clock 值複製到那一頁的 time-of-use 欄位**。
- 置換時，換掉 **time value 最小**的頁（**需要搜尋**整個 page table）。

##### LRU Implementation: Stack（堆疊）⭐

- 用**雙向鏈結串列（doubly linked list）** 維護一個 page number 的 stack：
  - **頁被引用時：把它移到最上面（top）** → top 永遠是 **MRU（most recently used）page**，bottom 是 **LRU page**。
  - **置換時不需要搜尋**（直接拿 bottom）。

> 📌 投影片例子：**Use a stack to record the most recent page references（Fig. 10.16）**
> reference string：**4 7 0 7 1 0 1 2 1 2 7 1 2**
>
> | 時間點 | stack（top → bottom） |
> |---|---|
> | a（引用完 …1 2 1 2 之後） | **2, 1, 0, 7, 4** |
> | b（再引用 7 之後） | **7, 2, 1, 0, 4** |
>
> 7 被引用，就從中間抽出來放到 top；bottom 的 **4** 是最久沒用的，下次置換就換它。

> 💡 補充：用雙向串列是因為「從中間抽出一個節點」需要改前後兩個指標，最多改 6 個指標，不需要搜尋。

#### Stack Algorithms（堆疊演算法）⭐⭐

- 有一類頁面置換演算法稱為 **stack algorithm**，滿足：
  - **n 個 frame 時記憶體中的頁集合，永遠是 n + 1 個 frame 時記憶體中頁集合的子集合（subset）。**
- **Stack algorithm 絕不會出現 Belady's anomaly。**
  - **OPT 和 LRU 都是 stack algorithm。**
  - **FIFO 不是**（所以會有 Belady's anomaly）。

> 💡 補充：直覺理解——LRU 中，n 個 frame 存的是「**最近用過的 n 頁**」，n + 1 個 frame 存的是「最近用過的 n + 1 頁」，前者一定包含在後者裡。所以多給 frame 只會多留住一些頁，不可能讓本來會 hit 的變成 miss。FIFO 沒有這個性質：多一個 frame 會改變「誰最早進來」的順序。

### 10.4.5 LRU-Approximation Page Replacement（LRU 近似）⭐⭐

- **很少系統提供足夠的硬體支援**來做真正的 LRU。
- 但很多系統提供一點幫助：**reference bit（參考位元）**。
- **Reference bit**：
  - 和每個 page table entry 關聯；
  - **頁被引用時由硬體設為 1**（一開始全部由 OS 清成 0）。
- **近似 LRU 的置換**：
  - **換掉 reference bit 是 0 的頁**（最近沒被用過的）。
  - 但**我們不知道使用的順序** → 所以只是 LRU 的**近似（approximation）**。

三種近似演算法：
- 10.4.5.1 Additional-Reference-Bits Algorithm
- 10.4.5.2 Second-Chance Algorithm
- 10.4.5.3 Enhanced Second-Chance Algorithm

#### 10.4.5.1 Additional-Reference-Bits Algorithm（額外參考位元演算法）⭐⭐

- **每隔固定的時間間隔記錄 reference bit**：
  - 每一頁在記憶體的表中保留一個 **8-bit 的 byte**（當作**最近 8 個時間間隔的歷史**）。
  - 每次計時器中斷時，把每頁的 reference bit **移進這個 byte 的最高位**，其他位元**右移一位**（最低位被丟掉 discarded），然後清除 reference bit。
- 把這個 8-bit byte 當作**無號整數（unsigned integer）**：**數值最小的就是 LRU 頁**。

> 📌 投影片例子：
>
> | Page | 目前 reference bit | 8-bit 歷史 | 數值 |
> |---|---|---|---|
> | 0 | 0 | **00000000** | 0（**最小 → LRU page**） |
> | 1 | 1 | 11111111 | 255（每個時段都有用到） |
> | 2 | 1 | 11010100 | 212 |
> | 3 | 0 | 01110101 | 117 |
>
> **Page 0 is the LRU page**（最近 8 個時段都沒用過）。

> 💡 補充例子：比較 **11000100** 和 **01110111**：
> - 前者 = 196，後者 = 119 → **後者比較小，比較像 LRU**。
> - 雖然後者被用過的次數比較多（6 次 vs 3 次），但前者**最近兩個時段都有用**（最高位是最近的時段），所以前者「比較新」。
> - 最高位代表**最近**的時段，越左邊的 1 代表越近期被用過。

#### 10.4.5.2 Second-Chance（Clock）Algorithm（第二次機會／時鐘演算法）⭐⭐⭐

- **基本上是 FIFO 置換演算法**，但是：
  - 如果被選中的頁 **reference bit 是 1**，就**給它第二次機會**：**清除它的 reference bit（設為 0）**，並把它的**到達時間重設為現在**（等於放到 queue 尾），然後繼續看下一頁。
  - 如果 **reference bit 是 0** → 換掉這一頁。
- **可以用 circular queue（環狀佇列）實作**——所以又叫 **clock algorithm（時鐘演算法）**：一個指標（像時鐘的指針）繞著環走。
- **需要 reference bit。**

> 📌 投影片例子（第 60 頁）：一欄頁的 reference bit 由上到下是 **0, 0, 1, 1, 0, 1, 1**，current pointer 指在第 3 頁（bit = 1）：
>
> | 位置 | 開始 | 指標經過第 3 頁 | 經過第 4 頁 | 結果 |
> |---|---|---|---|---|
> | 1 | 0 | 0 | 0 | |
> | 2 | 0 | 0 | 0 | |
> | 3 ← 指標 | **1** | **0**（給第二次機會） | 0 | |
> | 4 | **1** | 1 | **0**（給第二次機會） | |
> | 5 | 0 | 0 | 0 | **To be replaced** |
> | 6 | 1 | 1 | 1 | |
> | 7 | 1 | 1 | 1 | |
>
> 指標從第 3 頁開始：bit 是 1 → 清成 0、往下；第 4 頁 bit 是 1 → 清成 0、往下；**第 5 頁 bit 是 0 → 換掉它**。

> 📌 投影片：**Clock replacement（Fig. 10.17）**——左圖 next victim 指在 bit = 1 的頁，指標一路把 1 清成 0，停在第一個 bit = 0 的頁（右圖的 next victim）。

> 💡 補充：
> - **最壞情況**：所有頁的 reference bit 都是 1 → 指標繞一整圈把全部清成 0，回到起點換掉那一頁 → **退化成 FIFO**。
> - 頁被頻繁使用，reference bit 就會一直被設回 1，永遠不會被換掉。

#### 10.4.5.3 Enhanced Second-Chance Algorithm（加強版第二次機會）⭐⭐⭐

- **同時考慮 reference bit 和 modify bit**。
- **(reference bit, modify bit)** 這一對定義出 **4 種類別**：

| 類別 | (R, M) | 意義 | 換掉的優先順序 |
|---|---|---|---|
| 1 | **(0, 0)** | 最近**沒用**、也**沒修改** | **最適合換掉**（best page to replace） |
| 2 | **(0, 1)** | 最近沒用，但**被修改過** | 次之——換掉前**要寫回磁碟** |
| 3 | **(1, 0)** | 最近**有用**，但是乾淨的 | 很可能**馬上又會用到** |
| 4 | **(1, 1)** | 最近有用、**也被修改過** | 很可能又會用到，而且換掉前要寫回磁碟——**最不適合換** |

**做法**：
- 用和 clock 演算法一樣的方式，但**檢查每一頁屬於哪個類別**。
- **先找最低類別（(0, 0)）的所有頁，再找第二低的類別，……依此類推**。
- **換掉在「最低的非空類別」中遇到的第一頁**。
  - **可能要掃描 circular queue 好幾圈**。

> 💡 補充：為什麼 (0, 1) 比 (1, 0) 優先被換？(0, 1) 雖然要多一次磁碟寫入，但它**最近沒被用**，比較不會馬上又被需要；(1, 0) 最近才用過，換掉之後很可能馬上又 page fault，代價更大。

### 10.4.6 Counting-Based Page Replacement（以計數為基礎）⭐⭐

- 為每一頁維護一個**計數器**，記錄它**被引用的次數**。

| 演算法 | 換掉誰 | 理由 |
|---|---|---|
| **LFU（Least Frequently Used，最不常用）** | **count 最小**的頁 | **常被使用的頁 count 應該很大** |
| **MFU（Most Frequently Used，最常用）** | **count 最大**的頁 | **count 最小的頁可能是剛被帶進來、還沒機會被使用** |

> 💡 補充：
> - LFU 的問題：一頁在程式**初期**被大量使用，之後不再用，它的 count 還是很大，會一直佔著記憶體。解法：定期把 count **右移一位**（指數衰減的平均使用次數）。
> - LFU 和 MFU **都不常用**：實作成本高，而且效果不太能近似 OPT。

### 10.4.7 Page-Buffering Algorithms（頁面緩衝演算法）⭐

除了置換演算法本身，系統常配合以下做法：

1. **保留一個 free frame pool（空 frame 池）**：
   - page fault 時，**先把需要的頁讀進一個空 frame**，**之後才把 victim 寫出去**。
   - 讓 process **能盡快重新開始**，不用等 victim 寫完。
2. **維護一份 modified pages 的串列**：
   - **paging device 閒置時**，就把一個被修改過的頁寫到磁碟（並**清除它的 modify bit**）。
   - 這樣到要置換它時，它很可能已經是乾淨的，**不用再寫回**。
3. **保留 free frame pool，但記住每個 frame 裡原本是哪一頁**：
   - page fault 發生時，**先檢查需要的頁是不是還在 free-frame pool 裡**；如果在，直接拿回來用，**不需要 I/O**。
   - 用在 **VAX/VMS 系統**，搭配 **FIFO** 置換（彌補 FIFO 換錯頁的缺點）。

### 10.4.8 Applications and Page Replacement（應用程式與頁面置換）

- 有些 OS 讓**應用程式自己做記憶體管理和 I/O 緩衝**。
  - 給特殊程式能力，把**磁碟分割區（disk partition）當作一個很大的、連續的邏輯區塊陣列**來用，**沒有任何檔案系統的資料結構**。
  - 這個陣列有時稱為 **raw disk（原始磁碟）**，對它做的 I/O 稱為 **raw I/O（原始 I/O）**。

> 💡 補充：典型例子是**資料庫**——資料庫比 OS 更了解自己的資料存取模式，自己管理緩衝區比 OS 的通用演算法（例如 LRU）更有效率。例如資料倉儲常做大量循序讀取，LRU 會把舊頁換掉，但其實舊頁比較可能再被讀到，這時 MFU 反而比較好。

---

## 10.5 Allocation of Frames（頁框配置）

**怎麼把固定數量的空記憶體分配給各個 process？**

- 10.5.1 Minimum Number of Frames
- 10.5.2 Allocation Algorithms
- 10.5.3 Global vs. Local Allocation
- 10.5.4 Non-Uniform Memory Access

### 10.5.1 Minimum Number of Frames（最少頁框數）⭐⭐

- **每個 process 需要最少數量的 frame**：
  - **由指令集架構（instruction-set architecture）定義**。
  - 必須有**足夠的 frame 來存放任何一個指令可能引用到的所有不同頁**。（否則指令永遠執行不完：載入一頁又把另一頁換掉）
- **最多**能給多少則由**可用的實體記憶體量**決定。

> 📌 投影片例子：**IBM 370 需要 6 頁來處理 SS MOVE 指令**
> - **指令本身 6 bytes，可能跨 2 頁** → 2 頁
> - **要搬的來源（from）可能跨 2 頁** → 2 頁
> - **要搬的目的地（to）可能跨 2 頁** → 2 頁
>
> 2 + 2 + 2 = **6 頁**。所以分給 process 的 frame 少於 6 個時，這個指令可能永遠無法完成。

> 💡 補充：frame 數越少，page fault rate 越高，執行越慢；而且 page fault 時正在執行的指令要重新執行，所以一定要有足夠的 frame 放下「一個指令」所需的全部頁。

### 10.5.2 Allocation Algorithms（配置演算法）⭐⭐⭐

把 frame 分給各個 process 的方式：

| 方式 | 做法 |
|---|---|
| **Equal allocation（平均配置）** | 每個 process 分一樣多。例：**100 個 frame、5 個 process → 每個給 20 個** |
| **Proportional allocation（比例配置）** | **依 process 的大小**按比例分配可用記憶體 |
| **依優先權的比例配置** | 用**優先權（priority）** 而不是大小當作比例，或**大小和優先權的組合** |

#### Proportional Allocation（比例配置）⭐⭐⭐

- sᵢ = process pᵢ 的大小
- S = Σ sᵢ（所有 process 大小的總和）
- m = frame 的總數
- **aᵢ = pᵢ 分到的 frame 數 = (sᵢ / S) × m**

> 📌 投影片例子：
> m = **64**，s₁ = **10**，s₂ = **127**，S = 10 + 127 = **137**
> - a₁ = 10 / 137 × 64 = 4.67 ≈ **5**
> - a₂ = 127 / 137 × 64 = 59.33 ≈ **59**
>
> 5 + 59 = 64，剛好分完。

> 💡 補充：
> - aᵢ 必須是**整數**，而且要**大於等於最少頁框數**，總和不能超過 m。
> - 課本原本的例子是 m = 62，算出來 a₁ ≈ 4、a₂ ≈ 57。投影片改用 m = 64，算法相同。
> - multiprogramming 程度改變時（有 process 進來或離開），每個 process 的配額都會跟著重新計算。

### 10.5.3 Global vs. Local Allocation（全域與區域置換）⭐⭐⭐

| | **Global replacement（全域置換）** | **Local replacement（區域置換）** |
|---|---|---|
| 從哪裡選 victim | 從**所有 frame** 中選；**一個 process 可以拿走另一個 process 的 frame** | **只從自己被配置的 frame** 中選 |
| 優點 | 允許**高優先權的 process 從低優先權的 process 那裡選 frame** 來置換；**整體 throughput 通常比較高** | 只受**自己的 paging 行為**影響，效能比較穩定 |
| 缺點 | **process 無法控制自己的 page-fault rate**（會被別人影響） | 別人閒著的 frame 用不到，記憶體可能浪費 |

- **Global replacement 通常會有比較高的系統 throughput → 所以是比較常用的方法。**

> 💡 補充例子：**宿舍冰箱**——global 像整層樓共用一台冰箱，誰需要就把別人最久沒動的東西拿出來（自己的東西也可能被別人拿走）；local 像每個人一格專屬抽屜，只能整理自己的抽屜，空間不夠也不能佔用別人的。

#### 📌 投影片：Reclaiming pages（Fig. 10.18）⭐

- 縱軸是 **free memory（空記憶體量）**，有一條 **maximum threshold（上限門檻）** 和一條 **minimum threshold（下限門檻）**。
- 空記憶體**降到 minimum threshold 以下**（a、c 點）時 → **kernel 開始回收頁（kernel resumes reclaiming pages）**，把頁從各 process 拿回來放進 free-frame list。
- 空記憶體**回升到 maximum threshold**（b、d 點）時 → **kernel 暫停回收（kernel suspends reclaiming pages）**。

> 💡 補充：負責回收的 kernel routine 在 Linux 裡叫 **kswapd**、課本叫 **reapers**。它是一種 global replacement 的實作方式：不等到 free-frame list 完全用光才置換，而是維持在兩條門檻之間。如果空記憶體降到非常低，Linux 還有 **OOM killer（out-of-memory killer）** 會直接終止某個 process 釋放記憶體。

### 10.5.4 Non-Uniform Memory Access（NUMA，非一致性記憶體存取）⭐

- 很多系統是 **NUMA**——**存取記憶體的速度不一樣**。
  - 例如系統由好幾塊**系統板（system board）** 組成，每塊板子上有 CPU 和記憶體，彼此透過**系統匯流排**連接；CPU 存取**自己板子上的記憶體比較快**。
- **最佳效能來自配置「靠近」執行該 thread 的 CPU 的記憶體**：
  - 修改 scheduler，**盡可能把 thread 排程到同一塊系統板上**。
  - **Solaris** 的解法：建立 **lgroups（locality groups）**：
    - 記錄 **CPU／記憶體低延遲群組**的結構；
    - **scheduler 和 pager** 都會使用它；
    - 盡可能把一個 process 的**所有 thread 排在同一個 lgroup**，**所有記憶體也配置在這個 lgroup 內**。

> 💡 補充：這跟第 5 章多處理器排程的 **processor affinity** 是同一個概念——讓 thread 和它的資料待在一起。

---

## 10.6 Thrashing（猛移現象；輾轉現象）

### 什麼是 Thrashing ⭐⭐⭐

- 如果一個 process **沒有「足夠」的 frame**，**page-fault rate 會非常高**，導致：
  - **CPU 使用率很低**（大家都在等磁碟）；
  - **OS 以為需要提高 multiprogramming 的程度**；
  - **又加入另一個 process 到系統中**……情況更糟。
- **Thrashing：一個 process 忙著把頁換進換出（busy swapping pages in and out）。**
- **如果一個 process 花在 paging 的時間比執行的時間還多，它就是在 thrashing。**

#### 為什麼會發生？⭐⭐

如果 process **沒有足夠的 frame 來放「正在積極使用的頁（pages in active use）」**：
- 它會**很快 page fault**，並換掉某一頁；
- 但它**所有的頁都在積極使用中**，所以**換掉的那頁馬上又需要**；
- 於是**很快又 page fault，一次又一次**，不斷換掉「馬上又要拿回來」的頁。

#### 📌 投影片：A Thrashing Scenario（惡性循環）⭐⭐⭐

```
OS 監控 CPU 使用率 → CPU 使用率太低 → 提高 multiprogramming 程度
       ↑                                        ↓
ready queue 清空                         新 process 需要 free frames
       ↑                                        ↓
很多 process 排隊等 paging device ← 置換其他 process 的頁（global replacement）
                                                ↓
                                  被搶走頁的 process 執行 → page fault
                                                ↓
                                  再去置換其他 process 的頁（global replacement）……
```

> 📌 投影片：**Thrashing（Fig. 10.20）**——橫軸是 **degree of multiprogramming**，縱軸是 **CPU utilization**。一開始 CPU 使用率隨著 process 數增加而上升，到某個最高點之後**急遽下降**——那個下降的區域就是 **thrashing**（very high paging activity）。

> 💡 補充例子：**一張小書桌念好幾科**——書桌（記憶體）只放得下 2 本書，但你同時在讀需要參考 5 本書的作業。每查一本就要把另一本收回書架（換出），查完又要拿回來……你所有的時間都花在搬書，根本沒在讀書。這時「再多接一份作業」（提高 multiprogramming）只會更糟。

### Overcoming Thrashing（克服 thrashing）⭐⭐

- **當 multiprogramming 程度提高、CPU 使用率卻下降時 → 應該降低 multiprogramming 的程度。**
- 可以用 **local（或 priority）replacement algorithm** 限制 thrashing（一個 process thrashing 時，不能搶別人的 frame，不會拖別人下水），但是：
  - **平均 page fault 服務時間會增加**——因為 paging device 前面的**平均排隊更長**；
  - **即使沒有 thrashing 的 process，effective access time 也會增加**（要跟 thrashing 的 process 一起排隊等磁碟）。
- **要預防 thrashing，必須給 process 它需要的那麼多 frame。**
  - 可以用 **working-set strategy** 判斷 process **實際用到多少 frame**；
  - 這定義了 process 執行的 **locality model（區域性模型）**。

### Locality Model（區域性模型）⭐⭐⭐

- process 執行時，**會從一個 locality 移到另一個 locality**。
- **Locality（區域性）：一組被一起積極使用的頁。**
- locality 由**程式結構和資料結構**決定，例如 **subroutine（副程式）、array（陣列）**……
- **locality 之間可能重疊。**
- **如果配置的 frame 比目前 locality 的大小還少，process 就會 thrash。**

> **So, why does thrashing occur?**
> **Σ size of locality > total memory size**
> （所有 process 目前 locality 大小的總和 > 總記憶體大小）

> 📌 投影片：**Locality In A Memory-Reference Pattern（Fig. 10.21）**——橫軸是執行時間，縱軸是記憶體位址（page number）。圖上一塊一塊的點群就是不同的 locality：一段時間內集中引用某幾頁，然後移到另一組頁。

> 💡 補充例子：呼叫一個函式時，就進入一個新的 locality：函式的指令、它的區域變數、它用到的全域變數。函式返回後就離開這個 locality。這就是為什麼 demand paging 可行——**程式在一段時間內只會用到一小部分的頁**。

### 10.6.2 Working-Set Model（工作集模型）⭐⭐⭐

- **基於 locality 的假設。**
- **Δ（delta）：working-set window（工作集視窗）**，一個**固定數量的頁引用**，例如 10,000 個指令。
- **Working set（工作集）：最近 Δ 個頁引用中用到的頁的集合。**

> 📌 投影片例子：**page reference table**（Δ = 10）
> ```
> … 2 6 1 5 7 7 7 7 5 1 6 2 3 4 1 2 3 4 4 4 3 4 3 4 4 4 1 3 2 3 4 4 4 3 4 4 4 …
>                     ↑ t₁                                   ↑ t₂
> ```
> - 在 t₁ 往前看 10 個引用：**2 6 1 5 7 7 7 7 5 1** → **WS(t₁) = {1, 2, 5, 6, 7}**
> - 在 t₂ 往前看 10 個引用：**3 4 4 4 3 4 3 4 4 4** → **WS(t₂) = {3, 4}**
>
> process 在 t₂ 時的 locality 比 t₁ 小很多，只需要 2 個 frame。
>
> ⚠️ 投影片第 83 頁寫「(Fig. 9.20)」，是第 9 版課本的圖號，第 10 版是 **Fig. 10.22**。

**Working-Set Model 的特性**：
- **如果一頁在積極使用中，它就會在 working set 中。**
- **Working set 是程式 locality 的近似。**
- **Δ 的選擇非常重要：**

| Δ | 結果 |
|---|---|
| **太小** | **無法包含（encompass）整個 locality** |
| **太大** | **可能重疊好幾個 locality** |
| **Δ → ∞** | **working set = 整個程式** |

#### 用 Working Set Model 預防 Thrashing ⭐⭐⭐

- **Working-set size（WSSᵢ，工作集大小）**：process i 的 working set 中的頁數。
- **D = Σ WSSᵢ**（**total demand frames，總需求頁框數**）
- **如果 D > m（可用 frame 的總數）→ Thrashing**

**Working-set model 的使用方式**：
- **OS 監控每個 process 的 working set**，給每個 process **足夠的 frame 來放下它的 working set**。
- **D < m 時**：還有多的 frame → **可以啟動另一個 process**。
- **D > m 時**：OS **選一個 process 暫停（suspend）**，把它的頁寫出去，**它的 frame 重新分給其他 process**；被暫停的 process 之後可以再重新啟動。

**這個 working set 策略能預防 thrashing，同時讓 multiprogramming 程度盡可能高 → 最佳化 CPU 使用率。**

> 💡 補充例子：m = 100 個 frame，三個 process 的 WSS 分別是 30、40、25 → D = 95 < 100，系統正常，還剩 5 個 frame。
> 這時第四個 process 進來，WSS = 20 → D = 115 > 100 → 會 thrashing，所以 OS 不應該讓它進來（或暫停其中一個）。

#### Working Set Implementation（工作集的實作）⭐⭐

- **困難**：要追蹤 working set（它是一個**移動的視窗 moving window**，每次引用都在變）。
- **近似做法**：用**固定間隔的計時器中斷（fixed interval timer interrupt）** 加上 **reference bit**。

> 📌 投影片例子：**Δ = 10,000 個引用**
> - **每 5,000 個引用產生一次計時器中斷**；
> - 每頁在記憶體中**保留 2 個 bit**（記錄最近兩個時段）；
> - **每次計時器中斷時，把所有頁的 reference bit 複製到這 2 個 bit 中，然後清除 reference bit**；
> - **這 2 個 bit 加上目前的 reference bit 中至少有一個是 1 的頁，就被視為在 working set 中**。
>
> 💡 補充：為什麼是近似？因為只知道頁在「某個 5,000 次引用的時段內」被用過，不知道是時段內的哪個時間點。

- **改善**：減少不確定性——**增加歷史位元數和中斷頻率**。
  - 例如：**10 個 bit、每 1,000 個引用中斷一次**。
  - 但中斷越頻繁，處理中斷的成本越高。

### 10.6.3 Page-Fault Frequency（PFF，分頁錯誤頻率）⭐⭐⭐

- working set 的資訊對 **prepaging**（10.9.1）有用，但拿來**控制 thrashing 有點笨拙（clumsy）**。
- **PFF 採取更直接的做法。**
- **Thrashing 的特徵就是 page-fault rate 很高**。所以：
  - **page-fault rate 高 → 需要更多 frame**；
  - **page-fault rate 低 → frame 可能太多了**。
- **為理想的 page-fault rate 設定上限（upper bound）和下限（lower bound）。**

**直接量測並控制 page-fault rate 來預防 thrashing**：
- 設定「**可接受的**」page-fault rate：
  - **實際 rate 太低 → process 失去（loses）frame**；
  - **實際 rate 太高 → process 得到（gains）frame**；
    - **如果沒有空的 frame 可給**，就**選一個 process 暫停**，把它的 frame 釋放給 page-fault rate 高的 process。

> 📌 投影片圖示：縱軸 **page fault rate**、橫軸 **number of frames allocated to a process**，曲線隨 frame 增加而下降。
> - 曲線**高於 upper bound** 的區域 → **increase number of frames**
> - 曲線**低於 lower bound** 的區域 → **decrease number of frames**

> 💡 補充：**Working set vs. PFF**——working set 是「**算出** process 需要多少頁」（間接）；PFF 是「**看結果**（fault 多不多）再調整」（直接）。PFF 像空調的溫度控制：太熱就開大、太冷就關小。

---

## 10.7 Memory Compression（記憶體壓縮）⭐⭐

> 💡 補充（投影片只有圖）：**Memory compression** 是 paging 之外的另一種選擇——當空記憶體不夠時，不把被修改過的頁寫到 swap space，而是**把好幾個頁壓縮存進一個 frame**。這樣能釋放 frame，又不用做很慢的磁碟 I/O。

> 📌 投影片例子：
>
> **Fig. 10.24 Free-frame list before compression**
> - free-frame list：head → 7 → 2 → 9 → 21 → 27 → 16
> - modified frame list：head → 15 → 3 → 35 → 26
>
> **Fig. 10.25 Free-frame list after compression**
> - free-frame list：head → 2 → 9 → 21 → 27 → 16 → **15 → 3 → 35**
> - modified frame list：head → 26
> - **compressed frame list：head → 7**
>
> 💡 補充說明：系統從 free-frame list 拿出 **frame 7**，把 modified frame list 中的 **frame 15、3、35 三頁壓縮後存進 frame 7**，然後 15、3、35 這三個 frame 就被釋放、加到 free-frame list 的尾端。結果用掉 1 個 frame、空出 3 個 frame。之後如果要用到被壓縮的頁，就從 frame 7 解壓縮回來。
>
> ⚠️ 投影片第 91 頁寫成「Fig. 24」「Fig. 25」，課本編號是 **Fig. 10.24**、**Fig. 10.25**。

> 💡 補充：
> - **行動裝置（Android、iOS）大多不支援 swapping**（第 9 章 9.5），所以普遍使用記憶體壓縮。
> - **Windows 10**、**macOS** 也支援記憶體壓縮；macOS 會先壓縮，壓縮不夠才 page 到 SSD。
> - 壓縮需要花 CPU 時間，但比磁碟 I/O 快很多。

---

## 10.8 Allocating Kernel Memory（核心記憶體配置）

### 為什麼 kernel 記憶體要另外管理 ⭐⭐

**Kernel 記憶體通常從另一個 free-memory pool 配置**，和滿足一般 user-mode process 的那個串列不同，原因：
1. **Kernel 會請求各種不同大小的資料結構記憶體**（很多比一頁還小）
   - **應該盡量減少碎片造成的浪費**（kernel 的程式碼和資料通常**不受 paging 管理**，浪費了就真的浪費了）。
2. **某些硬體裝置會直接和實體記憶體互動**（不經過虛擬記憶體介面）
   - **需要配置在實體上連續的頁（physically contiguous pages）**。

管理配給 kernel process 的空記憶體的兩種策略：
- **10.8.1 Buddy System（夥伴系統）**
- **10.8.2 Slab Allocation（板塊配置）**

### 10.8.1 Buddy System（夥伴系統）⭐⭐⭐

- 從一個**固定大小、由實體上連續的頁組成的 segment** 配置記憶體。
- 用 **power-of-2 allocator（2 的次方配置器）** 從這個 segment 配置：
  - **以 2 的次方大小為單位滿足請求**（例如 4 KB、8 KB、16 KB……）；
  - **請求會被向上取整到下一個 2 的次方**；
  - 需要的比現有的區塊小時，**把目前的區塊切成兩個大小為「下一個較小的 2 的次方」的 buddies（夥伴）**；
    - **一直切，直到有適當大小的區塊**。

> 📌 投影片：**Buddy System Allocation（Fig. 10.26）**
> ```
>                  256 KB（physically contiguous pages）
>                 /                      \
>          128 KB  A_L                128 KB  A_R
>          /         \
>     64 KB B_L     64 KB B_R
>     /      \
> 32 KB C_L  32 KB C_R
> ```
> 💡 補充：課本這張圖的情境是 **kernel 請求 21 KB**：21 KB 向上取整成 **32 KB**。256 KB 切成兩個 128 KB（A_L、A_R），A_L 再切成兩個 64 KB（B_L、B_R），B_L 再切成兩個 32 KB（C_L、C_R），**C_L 就拿來滿足這個請求**。

**優點**：
- **相鄰的 buddies 可以快速合併**成更大的 segment，這個技術叫 **coalescing（聯合、接合）**。
  - 例如 C_L 釋放時，如果 C_R 也是空的，就合併回 B_L；B_L 和 B_R 都空就再合併回 A_L……

**缺點**：
- **Internal fragmentation（內部碎片）**：因為要向上取整到 2 的次方。

> 💡 補充例子：請求 **33 KB** → 只能給 **64 KB**，浪費 31 KB，將近一半。最壞情況可以浪費接近 **50%** 的配置空間。

### 10.8.2 Slab Allocation（板塊配置）⭐⭐⭐

- **Slab（板塊）**：由**一個或多個實體上連續的頁**組成。
- **Cache（快取）**：由**一個或多個 slab** 組成。
- **每一種獨特的 kernel 資料結構都有一個 cache。**
- 每個 cache 裡放的是 **objects（物件）**——也就是該 cache 所代表的 kernel 資料結構的 **instance（實例）**。
  - 例如：**semaphore objects、process descriptor objects**……

> 📌 投影片：**Slab Allocation（Fig. 10.27）**
> ```
> kernel objects        caches            slabs（physically contiguous pages）
>  3-KB objects  ──►  3-KB cache  ──►  slab（切成很多 3-KB 的格子）
>  7-KB objects  ──►  7-KB cache  ──►  slab（切成很多 7-KB 的格子）
> ```
> 每個 cache 只放**同一種大小**的物件，slab 被切成剛好是物件大小的格子。

> 💡 補充：運作方式
> - 建立 cache 時，裡面的物件一開始都標記為 **free**。
> - kernel 需要一個新的物件（例如建立新 process 需要一個 PCB）時，就從對應的 cache 拿一個 free 的物件，標記成 **used**。
> - 用完後**還回 cache**，標記成 free，**不會真的釋放記憶體**，下次可以直接重用（也省掉初始化的成本）。
> - Linux 中 slab 有三種狀態：**full（全部用完）、empty（全部空著）、partial（部分使用）**。配置時**先從 partial slab 找**，沒有才用 empty slab，再沒有才配置新的 slab。

**兩個主要好處**：
1. **沒有因為碎片而浪費的記憶體**：
   - 每種 kernel 資料結構都有自己的 cache，每個 cache 由一個或多個 slab 組成，**slab 被切成剛好是物件大小的格子** → 請求多大就給多大。
2. **記憶體請求可以很快被滿足**：
   - 特別適合管理**頻繁配置和釋放（frequently allocated and deallocated）** 物件的記憶體。
- 使用於 **Solaris、Linux**。

#### 📌 投影片：Slab Allocator Components（slab 配置器的組成）

```
Cache ──► Slab ──► Object、Object、…
      └─► Slab ──► Object、Object、…
```
一個 cache 有好幾個 slab，每個 slab 裡有好幾個 object。

#### 📌 投影片：Slab and Object Descriptors

- **Slab with Internal Descriptors（內部描述符）**：**slab descriptor**（記錄 `s_mem` 指向第一個物件、`free` 指向第一個空物件）**放在 slab 自己的開頭**，後面接著 Allocated Object、Free Object……
- **Slab with External Descriptors（外部描述符）**：slab descriptor **放在 slab 外面**（從一個 general cache object 配置），slab 裡全部都是物件。

> 💡 補充：物件比較小時用 internal（描述符佔的空間不多）；物件比較大時用 external，避免描述符讓一個 slab 少放一個物件。

#### 📌 投影片：Data Structures for General Purpose Objects Allocation/Deallocation

- **`kmalloc()` 與 `kfree()`**（Linux 3.8.2）：kernel 版的 malloc／free。
- **`malloc_sizes[]`** 陣列列出一系列一般用途的 cache 大小：**32、64、128、256、512、1024、2048、4096、8192、16384、32768、65536、131072、…、33554432** bytes。
- 每個大小指向一個 **cache descriptor**（**包含正確大小物件的 cache**）。
- `kmalloc(n)` 會找**大於等於 n 的最小那個 cache** 來配置。

> 💡 補充：例如 `kmalloc(100)` 會從 **128-byte** 的 cache 配置。這些大小也是 2 的次方，所以一般用途的 kmalloc 仍然會有一點 internal fragmentation；專用的 cache（例如 PCB 專用）才能做到大小剛好。

> ⚠️ 投影片第 99 頁之後的頁碼直接跳到 102（第 100、101 頁是沒有頁碼的圖），內容沒有缺。

---

## 10.9 Other Considerations（其他考量）

- 10.9.1 Prepaging
- 10.9.2 Page Size
- 10.9.3 TLB Reach
- 10.9.4 Inverted Page Tables
- 10.9.5 Program Structure
- 10.9.6 I/O Interlock and Page Locking

### 10.9.1 Prepaging（預先分頁）⭐⭐

- 使用 **pure demand paging** 時，process **剛啟動**或**被換出後重新啟動**時，**會發生大量的 page fault**。
- **Prepaging**：
  - **一次把所有會需要的頁帶進記憶體**（根據它的 **working set**）；
  - **防止一開始大量的 page fault**；
  - process 被 page out 時**記住它的 working set**，重新換入時就把整個 working set 一起帶回來。
- **要考慮**：**prepaging 的成本 ≶ 服務 page fault 的成本？**

> 💡 補充：假設預先載入 **s** 頁，其中只有比例 **α** 真的被用到。
> - 省下的：s × α 次 page fault 的成本
> - 浪費的：s × (1 − α) 個沒用到的頁的載入成本
> - **α 接近 0 → prepaging 虧本；α 接近 1 → prepaging 划算。**

### 10.9.2 Page Size Considerations（頁大小的考量）⭐⭐⭐

選擇 page size 必須考慮：

| 考量 | 傾向 | 理由 |
|---|---|---|
| **Table size（表格大小）** | **大頁** | page size 變小 → page 數變多 → **page table 變大** |
| **Fragmentation（碎片）** | **小頁** | 小頁讓記憶體利用得更好，**小頁能減少 internal fragmentation** |
| **I/O overhead（I/O 成本）** | **大頁** | 想減少 I/O 時間，就傾向用**大頁**（seek time、latency 是固定成本，一次多傳一點比較划算） |
| **Locality（區域性）** | **小頁** | 小頁讓每一頁**更精確地符合程式的 locality**；**解析度更好（better resolution）**，只需要隔離出真正需要的記憶體 → **I/O 更少、總配置的記憶體更少** |
| **Page fault 次數** | **大頁** | **大頁能減少 page fault 的次數** |

**總結**：
- **Internal fragmentation 和 locality 主張用小頁。**
- **Page table 大小和 I/O 時間主張用大頁。**
- 例：**Intel 80386 的頁是 4 KB**。
- **系統可以允許不同的 page size**，例如 **IBM/370 允許 2 KB 或 4 KB 的頁**。

> 💡 補充：歷史趨勢是 **page size 越來越大**——因為記憶體、CPU 速度進步得比磁碟快，page fault 的相對代價越來越高。現代系統也支援 **huge pages（大頁，例如 2 MB、1 GB）**（第 9 章 9.6.2 的 x86-64）。

### 10.9.3 TLB Reach（TLB 涵蓋範圍）⭐⭐⭐

- 和 TLB hit ratio 類似的一個指標：**TLB reach**。
- **TLB Reach：從 TLB 可以存取到的記憶體量。**
  - **TLB Reach = (TLB 中的 entry 數) × (Page Size)**
- **理想上，process 的 working set 都存在 TLB 中**；如果不是，process 會花相當多時間在 **page table** 中解析記憶體引用，而不是在 TLB 中。

> 💡 補充例子：TLB 有 **64** 個 entry、page size **4 KB** → TLB reach = 64 × 4 KB = **256 KB**。
> 如果改用 **2 MB** 的 huge page → TLB reach = 64 × 2 MB = **128 MB**，大了 512 倍。

#### 增加 TLB reach 的方法 ⭐

| 方法 | 缺點／說明 |
|---|---|
| **增加 TLB 的 entry 數** | TLB 是 associative memory，又貴又耗電 |
| **增加 page size** | 可能**增加碎片**，因為不是所有應用程式都需要大頁 |
| **提供多種 page size** | 讓**需要大頁的應用程式**有機會使用大頁，**又不會增加碎片** |

### 10.9.4 Inverted Page Tables（反轉分頁表）⭐

- 第 9 章的 inverted page table 能省記憶體，但 **demand paging 需要位置資訊來處理 page fault**——因為**被引用的頁可能目前不在記憶體中**，而 inverted page table 只記錄**在記憶體中**的頁。
- 所以 OS 必須**另外為每個 process 維護一個 external page table（外部分頁表）**，記錄**每個虛擬頁位於何處**（在磁碟的哪裡）。

> 💡 補充：external page table 只有在 **page fault 時**才需要查，所以它本身也可以被 page out（不用一直放在記憶體中）。但這樣可能一次 page fault 引發另一次 page fault（查 external page table 時又 fault），處理起來比較複雜。

### 10.9.5 Program Structure（程式結構）⭐⭐⭐

> 📌 投影片例子：
> ```java
> int A[][] = new int[128][128];
> ```
> - **page size = 128 words**（一個 int 一個 word）
> - 陣列是 **row major（列優先）** 存放：A[0][0], A[0][1], …, A[0][127] 在 **Page 0**；A[1][0] … A[1][127] 在 **Page 1**；…；A[127][0] … A[127][127] 在 **Page 127**。**每一列剛好一頁。**
> - 假設 **OS 配置少於 128 個 frame** 給這個程式。
>
> **程式 1（先跑 column、內層跑 row）**：
> ```java
> for (j = 0; j < A.length; j++)
>     for (i = 0; i < A.length; i++)
>         A[i][j] = 0;
> ```
> 內層迴圈每次 i 加 1，就跳到**下一列 = 下一頁**。一次內層迴圈碰到 128 頁，frame 不夠全部放下，所以每次都 page fault。
> → **128 × 128 = 16,384 次 page fault**
>
> **程式 2（先跑 row、內層跑 column）**：
> ```java
> for (i = 0; i < A.length; i++)
>     for (j = 0; j < A.length; j++)
>         A[i][j] = 0;
> ```
> 內層迴圈把**同一列（同一頁）** 的 128 個元素都清掉才換下一列。每一頁只 fault 一次。
> → **128 次 page fault**

> 💡 補充：
> - 結論：**寫程式時配合資料的存放方式（locality）**，可以大幅減少 page fault。C、C++、Java 都是 row major，所以**內層迴圈應該跑最後一個索引**。
> - 其他影響 locality 的因素：**stack 的 locality 很好**（總是存取頂端）、**hash table 的 locality 很差**（故意把資料打散）；**指標很多的語言**（如 C++、Java 的物件）locality 比較差。
> - 編譯器和 loader 也會影響：避免把一個 routine 放在跨頁的地方、把常互相呼叫的 routine 放在同一頁。

### 10.9.6 I/O Interlock and Page Locking（I/O 互鎖與頁鎖定）⭐⭐

- 有時候我們希望讓**某些頁被鎖定（locked）在記憶體中**（例如**用於 I/O 的 frame**）。

> 📌 投影片：**Reason Why Frames Used For I/O Must Be In Memory（Fig. 10.28）**
> 💡 補充說明情境：process A 要求從磁碟讀資料到它的 buffer，然後進入 waiting 讓出 CPU。這時 process B 執行並發生 page fault，用 **global replacement** 剛好選中 **A 的 buffer 所在的 frame** 當 victim 換出去，再把 B 的頁讀進這個 frame。之後磁碟控制器（DMA）把 A 要的資料寫進這個 frame——**寫到了 B 的頁上**！

**方法**：
1. **絕不對 user memory 做 I/O**：
   - **user memory ↔ system memory ↔ I/O device**：I/O 只在系統記憶體（kernel buffer）和裝置之間進行，再由 OS 複製到 user memory。
   - 缺點：**多一次複製**，成本高。
2. **允許頁被鎖定在記憶體中**：
   - **每個 frame 都附帶一個 lock bit（鎖定位元）**；
   - **被鎖定的 frame 不能被選為置換的 victim**。
   - I/O 完成後再解鎖。
- 例：**Macintosh、Solaris**……

> ⚠️ 投影片第 111 頁標題寫成「9.9.6 I/O Interlock」，是第 9 版課本的編號，第 10 版是 **10.9.6**。

> 💡 補充：lock bit 的其他用途——
> - **kernel 的頁通常都被鎖定**，不會被換出（很多 OS 不能處理 kernel 自己的 page fault）。
> - **低優先權 process 剛載入的頁**可以先鎖住，避免還沒用到就被高優先權 process 換掉（否則低優先權 process 白白 page fault 一次）。
> - 風險：鎖定的頁如果忘了解鎖，就永遠不能被使用了；所以很多 OS 只把 lock 當作「建議（hint）」。

---

## 10.10 Operating-System Examples（作業系統實例）

- 10.10.1 Linux
- 10.10.2 Windows
- 10.10.3 Solaris

> ⚠️ 投影片第 113 頁把 Solaris 也標成「10.10.2」，應為 **10.10.3 Solaris**（第 116 頁的標題是正確的 10.10.3）。

### 10.10.1 Linux ⭐

> 📌 投影片圖示：Linux 用兩個串列管理頁：
> ```
> new page ─► [ rear ── active_list ── front ] ──┐
>                 ▲  ▲ referenced                 │（從 front 移出）
>                 │  └─────────────┐              ▼
>                 └─ referenced ─ [ front ── inactive_list ── rear ] ◄┘
> ```
> - **新的頁**放進 **active_list** 的 **rear（尾端）**。
> - active_list 中的頁**被引用時**，移回 active_list 的 rear。
> - active_list **front（前端）** 的頁（最久沒被引用）會被移到 **inactive_list** 的 rear。
> - inactive_list 中的頁如果**又被引用**，就移回 **active_list** 的 rear。
> - 置換時，從 **inactive_list 的 front** 選 victim。

> 💡 補充：
> - 這是一種 **LRU-approximation clock 演算法**：每頁有一個 **accessed bit**（就是 reference bit），頁被存取時設為 1。
> - Linux 會讓兩個串列保持平衡：active_list 太大時，把 front 的頁移到 inactive_list。
> - 負責回收頁的 kernel daemon 是 **kswapd**，它會定期醒來檢查空記憶體量，低於門檻就開始掃描 inactive_list 回收頁（對應 10.5.3 的 reclaiming pages）。

### 10.10.2 Windows ⭐⭐

- 使用 **demand paging with clustering（有叢集的需求分頁）**：**clustering** 會把 **faulting page（發生 fault 的頁）周圍的頁**一起帶進來（利用 locality，一種 prepaging）。
- 每個 process 被分配 **working set minimum（工作集最小值）** 和 **working set maximum（工作集最大值）**：
  - **Working set minimum**：process **保證**在記憶體中擁有的**最少頁數**；
  - process **最多**可以被分配到 **working set maximum** 那麼多頁。
- 當系統的**空記憶體量低於某個門檻（threshold）** 時，會執行 **automatic working set trimming（自動工作集修剪）** 來恢復空記憶體量。
- **Working set trimming** 會從「**擁有的頁數超過其 working set minimum**」的 process 那裡移除頁。

> 💡 補充：例如某 process 的 working set minimum 是 50、目前有 80 頁，trimming 時最多可以拿走它 30 頁，讓它回到 50 頁。低於 minimum 的 process 不會被修剪。

### 10.10.3 Solaris ⭐⭐

- 維護一個**空頁串列（list of free pages）**，分配給發生 fault 的 process。
- 三個門檻參數（依空記憶體量由多到少）：

| 參數 | 意義 |
|---|---|
| **Lotsfree** | 空記憶體低於這個值時，**開始 paging**（threshold parameter to begin paging） |
| **Desfree** | 低於這個值時，**增加 paging**（threshold parameter to increasing paging） |
| **Minfree** | 低於這個值時，**開始 swapping**（threshold parameter to begin swapping） |

> 💡 補充：課本中 lotsfree 通常設為實體記憶體的 **1/64**。順序是 lotsfree > desfree > minfree。

- **Paging 由 pageout process 執行。**
- **Pageout 用修改過的 clock 演算法（modified clock algorithm）掃描頁。**
- **Scanrate（掃描速率）**：掃描頁的速度，範圍從 **slowscan** 到 **fastscan**。
- **空記憶體越少，pageout 被呼叫得越頻繁。**
- **Priority paging（優先分頁）**：**給 process 的程式碼頁（code pages）優先權**（比較不容易被換出）。

> 📌 投影片：**Solaris Page Scanner（Fig. 10.30）**
> 💡 補充說明：橫軸是空記憶體量（從 minfree、desfree 到 lotsfree），縱軸是 scan rate。空記憶體**等於 lotsfree** 時以 **slowscan**（例如每秒 100 頁）的速度掃描；空記憶體越少，掃描速率**線性增加**，到 minfree 時達到 **fastscan**（例如每秒 8192 頁）。

> 💡 補充：Solaris 的 pageout 是 **two-handed clock（雙指針時鐘）**：前面的指針（front hand）把每一頁的 reference bit 清成 0；後面的指針（back hand）隔一段距離跟在後面，如果某頁的 reference bit 還是 0（這段期間沒被用過），就把它放到 free list。兩個指針的距離叫 **handspread**。

---

## 計算與追蹤題整理

> 💡 補充：本章的計算與追蹤題整理在一起方便複習。

### 1. Demand paging 的 EAT ⭐⭐⭐

**EAT = (1 − p) × ma ＋ p × page fault time**

| ma | page fault time | p | EAT |
|---|---|---|---|
| 200 ns | 8 ms | 未知（投影片） | 200 + 7,999,800 p ns |
| 200 ns | 8 ms | 1/1000（💡） | ≈ 8,199.8 ns ≈ 8.2 μs |
| 200 ns | 8 ms | 下降 < 10%（投影片） | p < 0.0000025 |

**解題步驟**：① 單位全部換成 ns；② 代公式展開；③ 若問「效能下降不超過 x%」，就令 EAT < ma × (1 + x%) 解 p。

> 💡 補充練習：ma = 100 ns、page fault time = 10 ms，要求效能下降不超過 20%：
> - EAT = 100 + (10,000,000 − 100)p = 100 + 9,999,900p
> - 120 > 100 + 9,999,900p → p < 20 / 9,999,900 ≈ **0.000002**（大約每 500,000 次存取一次 fault）

### 2. Reference string ⭐

**page number = ⌊位址 ÷ page size⌋**，再把**緊接著的重複頁**去掉。

### 3. 頁面置換追蹤 ⭐⭐⭐

| 演算法 | 換掉誰 | 投影片字串、3 個 frame |
|---|---|---|
| **FIFO** | **最早進來**的 | **15** |
| **OPT** | **將來最久才用到**的 | **9** |
| **LRU** | **已經最久沒用到**的 | **12** |

**解題技巧**：
- 先把前 n 個不同的頁填進空 frame（這些都算 fault）。
- **FIFO**：記住進來的順序（可以在旁邊寫一個 queue）；**hit 不改順序**。
- **OPT**：往**右**看，找每頁**下一次出現**的位置，最遠（或不再出現）的換掉。
- **LRU**：往**左**看，找每頁**上一次出現**的位置，最遠的換掉；**hit 會更新**。
- 最後**數 fault 的次數**（記得包含一開始填空 frame 的）。

> 💡 補充練習：reference string **4, 1, 2, 4, 3, 1, 5, 2, 4, 1, 3, 5**
>
> | 演算法 | 3 個 frame | 4 個 frame |
> |---|---|---|
> | FIFO | 9 | 7 |
> | LRU | 11 | 9 |
> | OPT | 7 | 6 |
>
> **FIFO（3 個 frame，9 次）**：
>
> | 參考 | 4 | 1 | 2 | 4 | 3 | 1 | 5 | 2 | 4 | 1 | 3 | 5 |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|
> | frame 0 | 4 | 4 | 4 |  | 3 |  | 3 |  | 3 | 1 | 1 | 1 |
> | frame 1 |  | 1 | 1 |  | 1 |  | 5 |  | 5 | 5 | 3 | 3 |
> | frame 2 |  |  | 2 |  | 2 |  | 2 |  | 4 | 4 | 4 | 5 |
> | fault | ✱ | ✱ | ✱ |  | ✱ |  | ✱ |  | ✱ | ✱ | ✱ | ✱ |
>
> **LRU（3 個 frame，11 次）**：
>
> | 參考 | 4 | 1 | 2 | 4 | 3 | 1 | 5 | 2 | 4 | 1 | 3 | 5 |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|
> | frame 0 | 4 | 4 | 4 |  | 4 | 4 | 5 | 5 | 5 | 1 | 1 | 1 |
> | frame 1 |  | 1 | 1 |  | 3 | 3 | 3 | 2 | 2 | 2 | 3 | 3 |
> | frame 2 |  |  | 2 |  | 2 | 1 | 1 | 1 | 4 | 4 | 4 | 5 |
> | fault | ✱ | ✱ | ✱ |  | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ |
>
> **OPT（3 個 frame，7 次）**：
>
> | 參考 | 4 | 1 | 2 | 4 | 3 | 1 | 5 | 2 | 4 | 1 | 3 | 5 |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|
> | frame 0 | 4 | 4 | 4 |  | 3 |  | 5 |  | 5 |  | 5 |  |
> | frame 1 |  | 1 | 1 |  | 1 |  | 1 |  | 1 |  | 3 |  |
> | frame 2 |  |  | 2 |  | 2 |  | 2 |  | 4 |  | 4 |  |
> | fault | ✱ | ✱ | ✱ |  | ✱ |  | ✱ |  | ✱ |  | ✱ |  |
>
> 有趣的是這個字串 **LRU（11）比 FIFO（9）還差**——LRU 平均來說比 FIFO 好，但**不保證每個字串都比較好**。OPT 永遠是最少的。
> OPT 在引用 3（倒數第 2 個）時，frame 是 {5, 1, 4}，1 和 4 以後都不會再用到，任選一個換掉都可以，結果一樣是 7 次。

### 4. Belady's anomaly ⭐⭐

**只有 FIFO（非 stack algorithm）會有**。字串 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5：**3 個 frame 9 次、4 個 frame 10 次**。

### 5. Additional-reference-bits ⭐

8-bit 歷史當作無號整數，**最小的就是 LRU**。每次中斷：**reference bit 移進最高位、其他右移、最低位丟掉**。

### 6. Proportional allocation ⭐⭐

**aᵢ = sᵢ / S × m**（投影片：m = 64、s = 10 和 127 → 5 和 59）

### 7. Working set ⭐⭐

**WS(t) = 最近 Δ 個引用中出現過的頁**；**D = Σ WSSᵢ**；**D > m → thrashing**。

### 8. TLB reach ⭐

**TLB reach = entry 數 × page size**

### 9. Program structure ⭐⭐

陣列一列剛好一頁時：**外層跑 row → 128 次 fault；外層跑 column → 128 × 128 = 16,384 次 fault**。

### 10. Buddy system ⭐

請求**向上取整到 2 的次方**，從大區塊**一路對半切**到剛好大小；**internal fragmentation = 給的 − 要的**。

---

## 重點整理

### 本章主線 ⭐⭐⭐

| 步驟 | 概念 | 關鍵 |
|---|---|---|
| 1 | **Virtual memory** | 邏輯記憶體與實體記憶體分離，程式不必全部在記憶體 |
| 2 | **Demand paging** | lazy swapper／pager：用到才載入；valid-invalid bit |
| 3 | **Page fault** | trap → 查表 → 找 free frame → 讀入 → 改表 → restart |
| 4 | **EAT** | (1 − p) × ma + p × page fault time；p 必須極小 |
| 5 | **Copy-on-write** | fork 時共享頁，寫入才複製 |
| 6 | **Page replacement** | 沒有 free frame → 選 victim；modify bit 決定要不要寫回 |
| 7 | **Frame allocation** | 最少頁框數；equal／proportional；global／local |
| 8 | **Thrashing** | frame 不夠放 locality → paging 比執行還多 |
| 9 | **Working set／PFF** | 給 process 需要的 frame；D > m 就暫停 process |
| 10 | **Kernel memory** | buddy system、slab allocation |

### 頁面置換演算法比較 ⭐⭐⭐

| 演算法 | 換掉 | Belady's anomaly | 實作 | 備註 |
|---|---|---|---|---|
| **FIFO** | 最早進來的 | **會** | 簡單（queue） | 效能不一定好 |
| **OPT（MIN）** | 將來最久才用到的 | 不會（stack algorithm） | **做不到**（要知道未來） | page fault 最少，當比較基準 |
| **LRU** | 已經最久沒用到的 | 不會（stack algorithm） | 需要硬體：counter 或 stack | 效能接近 OPT |
| **Additional-reference-bits** | 8-bit 歷史值最小的 | — | reference bit + 計時器 | 近似 LRU |
| **Second-chance（clock）** | FIFO，但 R = 1 給第二次機會 | — | circular queue + reference bit | 全部 R = 1 時退化成 FIFO |
| **Enhanced second-chance** | (R, M) 類別最低的 | — | 可能要掃好幾圈 | (0,0) > (0,1) > (1,0) > (1,1) |
| **LFU** | 次數最少的 | — | counter | 很少用 |
| **MFU** | 次數最多的 | — | counter | 很少用 |

### 必背結論

1. **Virtual memory**：允許不完全在記憶體中的 process 執行；**logical address space 可以比 physical 大**；靠 **demand paging** 實作。
2. **Lazy swapper** 用到才載入；正確名稱是 **pager**。**Pure demand paging**：一頁都不預先載入。
3. **Valid-invalid bit = 0 → page fault**；OS 查表區分**不合法（abort）**與**不在記憶體（載入）**。
4. Page fault 處理：**trap → 查表 → free frame → 讀頁 → valid = 1 → restart 指令**。必須能 **restart any instruction**。
5. **EAT = (1 − p) × ma + p × page fault time**；ma 200 ns、fault 8 ms → **EAT = 200 + 7,999,800p**，下降 < 10% 需 **p < 0.0000025**。
6. **COW**：parent／child 共享頁，**有人修改才複製**；clone() 建立的 thread **共用同一個 mm_struct**。
7. 沒有 free frame：**終止 process、swap out 整個 process、或 page replacement**（最常用）。**Modify bit = 0 的 victim 不用寫回**。
8. 需要兩個演算法：**frame-allocation**（給幾個）與 **page-replacement**（換哪個）。
9. 投影片字串 3 frame：**FIFO 15、OPT 9、LRU 12**。**Belady's anomaly**：FIFO 下 1,2,3,4,1,2,5,1,2,3,4,5 → **3 frame 9 次、4 frame 10 次**。
10. **Stack algorithm**（OPT、LRU）：n frame 的頁集合 ⊆ n + 1 frame 的頁集合 → **不會有 Belady's anomaly**。
11. **Second-chance**：R = 1 就清成 0 給第二次機會；**enhanced** 用 (R, M) 分四類，**(0, 0) 最先換**。
12. **最少頁框數**由指令集架構決定（IBM 370 SS MOVE 需要 **6** 頁）；**proportional allocation aᵢ = sᵢ/S × m**。
13. **Global replacement** throughput 高、較常用，但 process 不能控制自己的 fault rate；**local** 只受自己影響。
14. **Thrashing**：花在 paging 的時間比執行還多；原因 **Σ locality 大小 > 記憶體大小**；OS 誤以為要提高 multiprogramming 而惡化。
15. **Working set**：最近 Δ 個引用用到的頁；**D = Σ WSSᵢ > m → thrashing → 暫停 process**。**PFF**：fault rate 高於上限就給 frame、低於下限就收回。
16. **Buddy system**：2 的次方、切成 buddies、可快速 **coalescing**，缺點是 **internal fragmentation**。**Slab**：每種 kernel 資料結構一個 cache，**沒有碎片、配置快**（Solaris、Linux）。
17. **Page size**：小頁 → 碎片少、locality 好；大頁 → page table 小、I/O 少、fault 少。**TLB reach = entry 數 × page size**。
18. **Program structure**：配合 row-major 存放，**內層迴圈跑最後一個索引**（128 vs. 16,384 次 fault）。
19. **I/O interlock**：用於 I/O 的 frame 要用 **lock bit** 鎖住，不能被選為 victim。
20. **Windows**：clustering、working set minimum／maximum、automatic working set trimming。**Solaris**：lotsfree／desfree／minfree、pageout、modified clock、slowscan～fastscan。**Linux**：active_list／inactive_list。

---

## 容易混淆的觀念對照

| 比較 | A | B |
|---|---|---|
| **Swapper vs. Pager** | 處理**整個 process** | 處理**個別 page**（demand paging 用 pager） |
| **Demand paging vs. Pure demand paging** | 用到才載入 | 連第一頁都不預先載入，一開始就 fault |
| **第 9 章 invalid vs. 第 10 章 invalid** | 不合法的頁 | 不合法**或**合法但不在記憶體中（要查表區分） |
| **Page fault vs. Invalid reference** | 合法但不在記憶體 → 載入 | 不合法 → abort |
| **Demand paging EAT vs. TLB EAT（第 9 章）** | (1 − p) × ma + p × page fault time | ma × α + 2ma × (1 − α) |
| **fork() vs. fork() with COW vs. clone()** | 複製全部頁 | 共享頁、寫入才複製 | 共用同一個位址空間（thread） |
| **Frame-allocation vs. Page-replacement algorithm** | 決定每個 process **給幾個** frame | 決定要**換掉哪個** frame |
| **FIFO vs. LRU** | 看**進來**的時間，hit 不更新 | 看**最後使用**的時間，hit 會更新 |
| **OPT vs. LRU** | 往**未來**看（將來最久才用到） | 往**過去**看（已經最久沒用到） |
| **Stack algorithm vs. 非 stack algorithm** | OPT、LRU，不會有 Belady's anomaly | FIFO，可能有 Belady's anomaly |
| **Reference bit vs. Modify (dirty) bit** | 頁**最近被用過**（讀或寫） | 頁**被寫過**，換掉前要寫回 |
| **Second-chance vs. Enhanced second-chance** | 只看 reference bit | 看 (reference, modify) 四種類別 |
| **LFU vs. MFU** | 換掉次數**最少**的 | 換掉次數**最多**的 |
| **Equal vs. Proportional allocation** | 每個 process 一樣多 | 依大小（或優先權）比例分配 |
| **Global vs. Local replacement** | 可以拿別人的 frame；throughput 高；無法控制自己的 fault rate | 只能換自己的；只受自己影響 |
| **Thrashing vs. 一般 page fault** | fault 多到花在 paging 比執行還多 | 正常的載入 |
| **Locality vs. Working set** | 一組被一起使用的頁（程式的性質） | 最近 Δ 個引用用到的頁（用來**近似** locality） |
| **Working set vs. PFF** | 算出需要多少頁（間接） | 看 fault rate 調整 frame（直接） |
| **Buddy system vs. Slab allocation** | 2 的次方切割，可 coalescing，有 internal fragmentation | 每種資料結構一個 cache，大小剛好，沒有碎片 |
| **Prepaging vs. Demand paging** | 一次把 working set 都載入 | 用到才載入 |
| **Paging vs. Memory compression** | 把頁寫到 swap space（磁碟） | 把好幾頁壓縮進一個 frame（記憶體內） |
| **TLB hit ratio vs. TLB reach** | 引用在 TLB 中找到的比例 | TLB 能涵蓋的記憶體量（entry 數 × page size） |

---

## 作業（Homework）

> 本章投影片沒有附作業。

> 💡 可以拿來自我練習的題型（見上面的[計算與追蹤題整理](#計算與追蹤題整理)）：給 ma、page fault time 算 EAT 或允許的 p；把位址序列轉成 reference string；用 FIFO／OPT／LRU 追蹤 page fault 並比較；驗證 Belady's anomaly；additional-reference-bits 找 LRU 頁；second-chance 指標移動；proportional allocation；給一段引用算 working set；TLB reach；陣列迴圈順序的 page fault 次數；buddy system 的切割與浪費。

---

## 英中詞彙總表

### A–D

| English | 中文 | 補充 |
|---|---|---|
| abort | 中止 | 不合法的引用 |
| accessed bit | 存取位元 | Linux 的 reference bit |
| active_list | 活躍串列 | Linux |
| additional-reference-bits algorithm | 額外參考位元演算法 | 8-bit 歷史 |
| allocation of frames | 頁框配置 | |
| automatic working set trimming | 自動工作集修剪 | Windows |
| backing store | 後備儲存區 | |
| Belady's anomaly | Belady 異常 | frame 增加，fault 反而增加 |
| buddy | 夥伴 | 切出來的兩半 |
| buddy system | 夥伴系統 | 2 的次方配置 |
| cache | 快取 | slab 配置中由 slab 組成 |
| circular queue | 環狀佇列 | clock 演算法 |
| clock algorithm | 時鐘演算法 | 同 second-chance |
| clone() | 複製（建立執行緒） | Linux，共用位址空間 |
| clustering | 叢集 | Windows 一起載入周圍的頁 |
| coalescing | 聯合、接合 | buddy 合併 |
| compressed frame list | 壓縮頁框串列 | |
| compulsory miss | 強制性錯誤 | 第一次載入的 fault |
| copy-on-write (COW) | 寫入時複製 | |
| counter | 計數器 | LRU 實作 |
| counting-based page replacement | 以計數為基礎的頁面置換 | LFU、MFU |
| degree of multiprogramming | 多元程式度 | |
| demand paging | 需求分頁 | |
| desfree | desfree 門檻 | Solaris，增加 paging |
| dirty bit | 髒位元 | 同 modify bit |
| doubly linked list | 雙向鏈結串列 | LRU stack |

### E–L

| English | 中文 | 補充 |
|---|---|---|
| effective access time (EAT) | 有效存取時間 | |
| enhanced second-chance algorithm | 加強版第二次機會演算法 | (R, M) 四類 |
| equal allocation | 平均配置 | |
| external page table | 外部分頁表 | 記錄頁在磁碟的位置 |
| fastscan | 快速掃描 | Solaris |
| FIFO page replacement | 先進先出頁面置換 | |
| frame-allocation algorithm | 頁框配置演算法 | |
| free-frame list | 空頁框串列 | |
| free-frame pool | 空頁框池 | |
| global replacement | 全域置換 | |
| huge page | 大頁 | |
| I/O interlock | I/O 互鎖 | |
| inactive_list | 非活躍串列 | Linux |
| instruction-set architecture | 指令集架構 | 決定最少頁框數 |
| kfree() | 核心記憶體釋放 | Linux |
| kmalloc() | 核心記憶體配置 | Linux |
| kswapd | kswapd 常駐程式 | Linux 回收頁 |
| lazy swapper | 懶惰的置換程式 | |
| LFU (least frequently used) | 最不常用 | |
| lgroup (locality group) | 區域群組 | Solaris NUMA |
| lightweight process | 輕量級行程 | Linux thread |
| local replacement | 區域置換 | |
| locality | 區域性 | 一組一起使用的頁 |
| locality model | 區域性模型 | |
| lock bit | 鎖定位元 | |
| lotsfree | lotsfree 門檻 | Solaris，開始 paging |
| LRU (least recently used) | 最近最少使用 | |
| LRU-approximation | LRU 近似 | |

### M–P

| English | 中文 | 補充 |
|---|---|---|
| memory compression | 記憶體壓縮 | |
| memory map | 記憶體對應 | |
| MFU (most frequently used) | 最常用 | |
| minfree | minfree 門檻 | Solaris，開始 swapping |
| minimum number of frames | 最少頁框數 | |
| mm_struct | 記憶體描述結構 | Linux |
| modified clock algorithm | 修改過的時鐘演算法 | Solaris pageout |
| modify bit | 修改位元 | 被寫過要寫回 |
| MRU (most recently used) | 最近使用 | stack 頂端 |
| NUMA (non-uniform memory access) | 非一致性記憶體存取 | |
| object | 物件 | slab 中的資料結構實例 |
| OOM killer | 記憶體不足終止器 | Linux |
| optimal page replacement (OPT, MIN) | 最佳頁面置換 | |
| page buffering | 頁面緩衝 | |
| page fault | 分頁錯誤 | |
| page-fault frequency (PFF) | 分頁錯誤頻率 | |
| page-fault rate | 分頁錯誤率 | p |
| page-fault service time | 分頁錯誤服務時間 | 約 8 ms |
| page locking | 頁鎖定 | |
| page replacement | 頁面置換 | |
| page-replacement algorithm | 頁面置換演算法 | |
| pageout | 頁面換出程序 | Solaris |
| pager | 分頁程式 | |
| power-of-2 allocator | 2 的次方配置器 | |
| prepaging | 預先分頁 | |
| priority paging | 優先分頁 | Solaris，code 頁優先 |
| proportional allocation | 比例配置 | aᵢ = sᵢ/S × m |
| pure demand paging | 純需求分頁 | |

### R–Z

| English | 中文 | 補充 |
|---|---|---|
| raw disk | 原始磁碟 | 沒有檔案系統結構 |
| raw I/O | 原始 I/O | |
| reclaiming pages | 回收頁 | |
| reference bit | 參考位元 | |
| reference string | 參考字串 | |
| restart instruction | 重新執行指令 | |
| row major | 列優先 | |
| scanrate | 掃描速率 | Solaris |
| second-chance algorithm | 第二次機會演算法 | |
| secondary memory | 次要記憶體 | 磁碟或 NVM |
| slab | 板塊 | 實體連續的頁 |
| slab allocation | 板塊配置 | |
| slab descriptor | 板塊描述符 | |
| slowscan | 慢速掃描 | Solaris |
| sparse address space | 稀疏位址空間 | |
| stack algorithm | 堆疊演算法 | 不會有 Belady's anomaly |
| swap device | 置換裝置 | |
| swap space | 置換空間 | |
| task_struct | 行程描述結構 | Linux |
| thrashing | 猛移現象、輾轉現象 | |
| time-of-use field | 使用時間欄位 | LRU counter |
| TLB reach | TLB 涵蓋範圍 | entry 數 × page size |
| valid-invalid bit | 有效-無效位元 | |
| vfork() | 虛擬 fork | 共用父行程位址空間 |
| victim frame | 犧牲頁框 | |
| virtual address space | 虛擬位址空間 | |
| virtual memory | 虛擬記憶體 | |
| vm_area_struct | 虛擬記憶體區域結構 | Linux |
| working set | 工作集 | |
| working-set maximum | 工作集最大值 | Windows |
| working-set minimum | 工作集最小值 | Windows |
| working-set model | 工作集模型 | |
| working-set size (WSS) | 工作集大小 | |
| working-set window (Δ) | 工作集視窗 | |
| zero-fill-on-demand | 需要時填零 | |
