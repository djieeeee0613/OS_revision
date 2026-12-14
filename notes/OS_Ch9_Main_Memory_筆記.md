# 作業系統 Chapter 9：Main Memory（主記憶體）筆記

> **教材**：*Operating System Concepts*, 10th ed.（Silberschatz, Galvin, Gagne）
> **投影片**：Mei-Ling Chiang 教授，暨南大學資管系（2026/12/08，共 117 頁）
> **筆記說明**：
> - 英文專有名詞第一次出現時以「**English（中文）**」標示，文末有完整詞彙表。
> - 標示「📌 投影片例子」者出自投影片；標示「💡 補充例子」或「💡 補充」者是為了幫助理解另外加的比喻、說明或計算練習，不在投影片內。
> - 標示「⚠️」者是投影片中疑似筆誤或需要留意的地方。
> - 投影片 PDF 中 EAT 公式的希臘字母（α、ε）沒有被抽出文字，本筆記依投影片圖片補上。
> - 本章的計算（位址轉換、page table 大小、EAT）是**考試重點**，每一種都附了算法和例子。

---

## 目錄

- [0. 本章要回答的問題](#0-本章要回答的問題)
- [開場：為什麼需要記憶體管理](#開場為什麼需要記憶體管理)
- [9.1 背景](#91-背景-background)
- [9.2 連續記憶體配置](#92-連續記憶體配置-contiguous-memory-allocation)
- [9.3 分頁](#93-分頁-paging)
- [9.4 Page Table 的結構](#94-page-table-的結構-structure-of-the-page-table)
- [9.5 Swapping](#95-swapping置換)
- [9.6 Intel 32／64 位元架構](#96-例子intel-32-與-64-位元架構)
- [9.7 ARMv8 架構](#97-例子armv8-架構)
- [計算題整理](#計算題整理)
- [重點整理](#重點整理)
- [容易混淆的觀念對照](#容易混淆的觀念對照)
- [作業（Homework）](#作業homework)
- [英中詞彙總表](#英中詞彙總表)

---

## 0. 本章要回答的問題

| 問題 | 中文 | 對應章節 |
|---|---|---|
| How does the hardware protect memory? | 硬體怎麼保護記憶體？ | 9.1.1 |
| When are program addresses bound to memory addresses? | 程式的位址什麼時候對應到真正的記憶體位址？ | 9.1.2 |
| What is the difference between **logical** and **physical** addresses? | **邏輯位址**和**實體位址**有什麼不同？ | 9.1.3 |
| How do we allocate memory **contiguously**, and what goes wrong? | 怎麼**連續**配置記憶體？會有什麼問題？ | 9.2 |
| How does **paging** work? | **分頁**怎麼運作？ | 9.3 |
| How do we keep large page tables manageable? | page table 太大怎麼辦？ | 9.4 |
| What is **swapping**? | 什麼是**置換**？ | 9.5 |
| How do real CPUs (Intel, ARM) do it? | 真實的 CPU 怎麼做？ | 9.6–9.7 |

**本章大綱**：9.1 Background → 9.2 Contiguous Memory Allocation → 9.3 Paging → 9.4 Structure of the Page Table → 9.5 Swapping → 9.6 Example: The Intel 32 and 64-bit Architectures → 9.7 Example: ARMv8 Architecture → 9.8 Summary

> 💡 補充：一句話抓住本章——**CPU 產生的位址（logical address）不是記憶體真正的位址（physical address），中間要經過硬體（MMU）轉換。** 本章從最簡單的「加一個 base」講到「分頁」，再講 page table 太大時的各種結構。

---

## 開場：為什麼需要記憶體管理

📌 投影片前幾頁的複習：
- **OS 服務總覽（Fig. 2.1）**：記憶體管理是 OS 提供的核心服務之一。
- **Microkernel OS**：在 microkernel 架構中，**記憶體管理、行程管理、IPC** 留在 kernel mode 的 microkernel 裡，其他服務（例如 UNIX system process）跑在 user mode。

### Memory Management 的目的

- 為了同時提高 **CPU utilization（CPU 使用率）** 和使用者的 **response time（回應時間）**，必須讓**好幾個 process 同時放在記憶體中**（共用記憶體）。
- 記憶體管理的方法很多，從最原始的 **bare-machine（裸機）** 做法到 **paging（分頁）** 都有。
- **要選哪種方法取決於硬體設計**；大多數演算法都**需要硬體支援**。

> ⚠️ 投影片第 5 頁原文「several processes must be kept in memory must share memory)」有多餘的字和括號，意思是：好幾個 process 必須同時放在記憶體中（共用記憶體）。

> 📌 投影片圖示：
> - **Concurrent Execution**：RAM 裡同時有 OS、Process #1、Process #2。
> - **Job Scheduling + CPU Scheduling**：Job 1–4 都放在記憶體中，CPU 輪流執行它們。

### PCB 中的記憶體管理資訊

📌 投影片用三張圖帶出本章的兩大主角：

| 方法 | PCB 中存的記憶體資訊 | 硬體支援 |
|---|---|---|
| 連續配置（9.1、9.2） | **base register** 和 **limit register** 的值 | base／limit registers |
| 分頁（9.3） | **page table**（的位置） | **paging hardware**，在 CPU 中的 **MMU** |

> 💡 補充：第 3 章講過 **PCB（Process Control Block）** 中有一欄「memory-management information」，本章就是在講這一欄存的是什麼。

---

## 9.1 背景 (Background)

- **9.1.1 Basic Hardware（基本硬體）**
- **9.1.2 Address Binding（位址繫結）**
- **9.1.3 Logical vs. Physical Address Space（邏輯與實體位址空間）**
- **9.1.4 Dynamic Loading（動態載入）**
- **9.1.5 Dynamic Linking and Shared Libraries（動態連結與共享函式庫）**

### 9.1.1 Basic Hardware（基本硬體）⭐

必須確保系統正確運作：
- **保護 OS** 不被 user process 存取，
- **保護 user process 彼此**不互相干擾。

**記憶體保護必須由硬體提供**（如果每次存取都要 OS 介入檢查，會太慢）。要確保**每個 process 有自己獨立的記憶體空間**。

#### Base 與 Limit Registers ⭐⭐

為了做到記憶體保護，加兩個 register 來決定 process 可以存取的**合法位址範圍**：

| Register | 中文 | 內容 |
|---|---|---|
| **Base register** | 基底暫存器 | 最小的合法**實體**記憶體位址 |
| **Limit register** | 界限暫存器 | 合法範圍的**大小** |

- 範圍外的記憶體受到保護。
- **CPU 硬體會把 user mode 下產生的每一個位址**都拿來和這兩個 register 比較。

> 📌 投影片例子（Fig. 9.1）：
>
> | 位址 | 內容 |
> |---|---|
> | 880000–1024000 | operating system |
> | 420940–880000 | process |
> | **300040–420940** | **process（這個 process 的範圍）** |
> | 256000–300040 | process |
> | 0–256000 | （空） |
>
> base register = **300040**，base + limit = **420940**，所以 limit = 420940 − 300040 = **120900**。
> 這個 process 只能存取 **300040 ≤ 位址 < 420940**。
>
> ⚠️ 投影片第 14 頁把「limit register」的標籤指在 **base + limit（420940）** 那格。依課本定義，limit register 存的是**範圍大小 120900**，420940 是 base + limit 算出來的上界。

#### 📌 投影片例子：Context Switch 時

每個 process 的 PCB 裡都存著自己的 `pc, sp, base, limit, …`。
- **Context switch** 時：把目前 CPU 中的這些值**存回**舊 process 的 PCB（save context），再從新 process 的 PCB **載入**（reload context）。
- 所以每個 process 跑的時候，base／limit register 裡都是**自己的**範圍。

#### Protection Hardware（Fig. 9.2）⭐

```
          address
CPU ─────────────► [ address ≥ base ? ] ──yes──► [ address < base + limit ? ] ──yes──► memory
                          │ no                              │ no
                          ▼                                 ▼
            trap to operating system monitor — addressing error
```

- 兩個條件都成立才能存取；否則 **trap 給 OS**，當作**定址錯誤（addressing error）**，通常是 fatal error。

**其他重點**：
- **載入 base 和 limit register 的指令是 privileged instruction（特權指令）** → 只有 **OS** 能載入它們（user process 不能自己改範圍）。
- 在 **kernel mode** 執行時，OS 可以**不受限制地存取** OS 和使用者的記憶體（例如要把使用者程式載進來、處理 system call 的參數）。

> 💡 補充例子：base／limit 像是**旅館房卡**——房卡只能開你這間房（base 開始、limit 大小）；房卡由櫃檯（OS）製作（特權指令），房客自己不能改；櫃檯人員（kernel mode）則有萬用卡可以進所有房間。

### 9.1.2 Address Binding（位址繫結）⭐⭐

- 程式必須**被載入記憶體、放進一個 process 裡**才能執行。
- **Input queue（輸入佇列）**：在磁碟上、**等著被載入記憶體**執行的 process 集合。
- 大多數系統允許 user process 放在**實體記憶體的任何位置**。

> 📌 投影片例子：**Multiple-Partition Allocation**——記憶體中 OS、process 5、process 8、process 2；process 8 結束後空出位置，process 9 被放進去；接著 process 10 也放進去……每次 process 的位置都不一樣。
> 所以程式在寫的時候**不可能知道自己會被放在哪裡**。

#### 位址的不同表示方式

使用者程式在執行前要經過好幾個步驟（Fig. 9.3），每個步驟中位址的表示方式不同：

| 階段 | 位址形式 | 例子 |
|---|---|---|
| **Source program（原始程式）** | **Symbolic（符號）** 位址 | 變數名稱 `count` |
| 經過 **compiler（編譯器）** | **Relocatable（可重定位）** 位址 | 「距離這個模組開頭 **14** bytes」 |
| 經過 **linkage editor（連結編輯器）或 loader（載入器）** | **Absolute（絕對）** 位址 | **74014** |

**每一次 binding 都是從一個位址空間對應（mapping）到另一個位址空間。**

> 📌 投影片例子：
> ```c
> #include <stdio.h>
> int count = 3;
> void main()
> {
>     count++;
>     printf("count=%d", count);
> }
> ```
> 編譯後 executable image 的 text section 變成：
> ```
> load  eax, [14]     ; 把位址 14 的值（count）載入 eax
> inc   eax
> store eax, [14]
> ```
> data section 中位址 14 存著 `3`。載入記憶體變成 process 後，[14] 要對應到 RAM 中真正的位置。

#### Multistep Processing of a User Program（Fig. 9.3）

```
source program ──compiler──► object file ──┐
                                           ├──linker──► executable file ──loader──► program in memory
              other object files ──────────┘                                ▲
                                                    dynamically linked libraries ── dynamic linking
   └──── compile time ────┘                  └── load time ──┘        └── execution time (run time) ──┘
```

#### 三個 binding 時間點 ⭐⭐⭐

把指令和資料 bind 到記憶體位址，可以在以下任一階段做：

| 時間點 | 條件 | 產生的程式碼 | 特點 |
|---|---|---|---|
| **Compile time（編譯時）** | **編譯時就知道** process 會放在記憶體哪裡 | **Absolute code（絕對碼）** | **起始位置改變就要重新編譯**。例：MS-DOS 的 **.COM** 程式 |
| **Load time（載入時）** | 編譯時**不知道**會放哪裡 | **Relocatable code（可重定位碼）** | **載入時**由 loader 把 relocatable code 對應成 absolute address；位置改變只要**重新載入** |
| **Execution time（執行時）** | process 在**執行期間可能被搬到**別的記憶體區段 | relocatable code，經 **MMU** 轉換 | binding **延到執行時**；**需要硬體支援**位址對應（例如 base 和 limit register）。**大多數 OS 用這個** |

> 📌 投影片例子：**Relocation（重新定址、改變位置）**
> 一段程式從位址 0000 開始，0006 的指令 `4B10 1036` 是「`+JSUB RDREC`」（跳到副程式 RDREC），RDREC 在位址 **1036**。
>
> | 載入位置 | 程式範圍 | 指令中的位址要改成 |
> |---|---|---|
> | (a) 0000 | 0000–1078 | **1036** |
> | (b) 5000 | 5000–6076 | 5000 + 1036 = **6036** |
> | (c) 7420 | 7420–8496 | 7420 + 1036 = **8456** |
>
> **Load-time binding**：loader 載入時就把指令裡的 1036 **改寫**成 6036 或 8456。

> 📌 投影片例子：**Dynamic relocation（動態重定位）**
> 同一段程式不論被放在 0000、5000、7420，指令裡**一直都是 1036（logical address）**，不改寫；**執行時**由 MMU 加上該 process 的起始位置，才得到真正的實體位址。

> 📌 投影片：**Swapping** 與 **Compaction** 都需要 execution-time binding——process 被換出去再換回來時可能放在不同位置；compaction 會把 process 搬來搬去。

> 💡 補充例子：**寄信地址**
> - Compile time：信封上直接寫死「台北市某路 1 號」，搬家就要重寫所有信（重新編譯）。
> - Load time：信封寫「我家」，寄出前（載入時）才填上真正地址；搬家要重新填。
> - Execution time：信封永遠寫「我家」，郵局（MMU）每次投遞時才查你現在住哪——你可以隨時搬家。

### 9.1.3 Logical vs. Physical Address Space ⭐⭐⭐

| | **Logical address（邏輯位址）** | **Physical address（實體位址）** |
|---|---|---|
| 誰產生／誰看到 | **CPU 產生**的位址 | **記憶體單元（memory unit）看到**的位址（載入 memory-address register 的那個） |
| 別名 | **Virtual address（虛擬位址）** | — |
| 集合 | 程式產生的所有邏輯位址 = **logical address space** | 對應的所有實體位址 = **physical address space** |

- 在 **compile-time** 和 **load-time** binding 中，**logical address 和 physical address 相同**。
- 在 **execution-time** binding 中，**logical（virtual）和 physical address 不同**。

### Memory-Management Unit（MMU）⭐⭐

- 執行時把 virtual address 對應到 physical address 的工作由 **MMU（記憶體管理單元）** 完成，**MMU 是硬體裝置**。
- 簡單的 MMU：**base-register scheme**——此時 base register 改叫 **relocation register（重定位暫存器）**，**user process 產生的每一個位址**送到記憶體時，都會**加上 relocation register 的值**（Fig. 9.4）。
- **使用者程式只處理 logical address，永遠看不到真正的 physical address。**

> 📌 投影片例子：**Dynamic Relocation Using a Relocation Register（Fig. 9.5）**
>
> ```
>          logical address              physical address
> CPU ──────── 346 ────────► ( + ) ──────── 14346 ────────► memory
>                              ▲
>                    relocation register
>                          14000
> ```
> logical address **346** + relocation register **14000** = physical address **14346**。

> 💡 補充：使用者程式以為自己的位址是 0 到 max，實際上是 R + 0 到 R + max（R 是 relocation register 的值）。例如程式可以建一個指向位址 346 的指標、拿來比較大小，全都在 logical 層次上運作；只有真的存取記憶體時，MMU 才把它變成 14346。

### 9.1.4 Dynamic Loading（動態載入）⭐

- **Routine（常式）要被呼叫時才載入**。
- **更好的記憶體空間使用率**：沒用到的 routine **永遠不會被載入**。
- 適合需要**大量程式碼處理不常發生的情況**時，例如 **error routines（錯誤處理常式）**。
- **不需要 OS 特別支援**；**由使用者負責**設計程式來利用這個方法。
- OS 可以提供 library routine 來幫助程式設計師實作 dynamic loading。

> 💡 補充：流程是——呼叫某個 routine 時，先檢查它有沒有在記憶體中；沒有的話，由 **relocatable linking loader** 把它載入並更新位址表，再把控制權交給它。

### 9.1.5 Dynamic Linking and Shared Libraries ⭐⭐

**Static linking（靜態連結）**：有些 OS 只支援 static linking——系統語言的函式庫被當作一般的 object module，由 loader **合併進執行檔（binary program image）** 裡。
→ 每個程式都有一份自己的函式庫拷貝，浪費磁碟和記憶體。

**Dynamic linking（動態連結）**：
- **連結延到執行時（execution time）** 才做。
- 通常用在**系統函式庫**，例如語言的 subroutine library。
- 執行檔中，**每個函式庫 routine 的引用處都放一個 stub（小樁）**：
  - stub 是一小段程式碼，指出**如何找到**記憶體中的函式庫 routine，或者**如果還不在記憶體中，要怎麼載入**函式庫。
  - stub **把自己替換成 routine 的位址**，然後執行 routine。
  - **下一次**執行到這段程式時，就**直接執行**函式庫 routine，**不再有動態連結的成本**。

> 📌 投影片圖示：process A 和 process B 各自有 stub，指向**同一份** shared library。

**Shared libraries（共享函式庫）**：
- 系統函式庫**更新時不需要重新連結所有程式**。
- 通常**需要 OS 幫忙**：OS 要檢查需要的 routine 是否在**另一個 process 的記憶體空間**中，或允許**多個 process 存取同一塊記憶體位址**。

> 💡 補充：實際例子——Windows 的 **DLL（Dynamic Link Library）**、Linux 的 **.so（shared object）**，例如 `libc.so`。
> **Dynamic loading vs. dynamic linking**：dynamic loading 是**載入**延後（使用者自己處理，OS 不用幫忙）；dynamic linking 是**連結**延後（通常需要 OS 幫忙，因為涉及多個 process 共享）。

---

## 9.2 連續記憶體配置 (Contiguous Memory Allocation)

**每個 process 放在一塊連續（contiguous）的記憶體區段中。**

- **9.2.1 Memory Protection**
- **9.2.2 Memory Allocation**
- **9.2.3 Fragmentation**

### 9.2.1 Memory Protection（記憶體保護）

主記憶體通常分成兩個 partition（分割區）：
- **Resident OS（常駐的 OS）**：通常放在 **low memory（低位址）**，連同 **interrupt vector（中斷向量）**。
- **User processes**：放在 **high memory（高位址）**。

記憶體保護的目標：
- 保護 OS 不被 user process 破壞；
- 保護 user process 彼此。

#### 用 relocation register ＋ limit register 做保護 ⭐⭐

| Register | 內容 |
|---|---|
| **Relocation register** | **最小的實體位址**（例：100040） |
| **Limit register** | **logical address 的範圍**（例：74600） |

- 每個 logical address **必須小於 limit register**；
- MMU 再把 logical address **加上 relocation register** 動態對應成 physical address。

> 📌 投影片：**Hardware support for relocation and limit registers（Fig. 9.6）**
> ```
>                 limit register          relocation register
>                       │                         │
>        logical        ▼          yes            ▼        physical
> CPU ───address──► [ < limit ? ] ─────────► ( + ) ──────address────► memory
>                       │ no
>                       ▼
>             trap: addressing error
> ```
>
> ⚠️ 投影片第 43 頁寫「(Fig. 8.6)」，是第 9 版課本的編號，第 10 版是 **Fig. 9.6**（第 44 頁標題就是 Fig. 9.6）。

> ⭐ **兩種保護方式的差別**（很容易搞混）：
>
> | | 9.1.1 base ＋ limit（Fig. 9.2） | 9.2.1 relocation ＋ limit（Fig. 9.6） |
> |---|---|---|
> | CPU 產生的是 | **physical address** | **logical address** |
> | 檢查 | base ≤ address < base + limit | **logical address < limit** |
> | 是否加上 base | **不加**，直接用 | **檢查通過後加上** relocation register |
> | 比較次數 | 兩次（≥ 和 <） | 一次（<） |

> 💡 補充例子：relocation = 100040、limit = 74600
> - logical 0 → 合法，physical = 100040
> - logical 74599 → 合法，physical = 174639
> - logical 74600 → **≥ limit，trap**
>
> Context switch 時，dispatcher 會把新 process 的 relocation 和 limit 值載入這兩個 register。

### 9.2.2 Memory Allocation（記憶體配置）⭐

**Variable partition scheme（可變分割區）**：
- OS 維護一個**表格（table）**，記錄記憶體哪些部分**可用**、哪些**被佔用**。
- **Hole（空洞）**：一塊可用的記憶體。不同大小的 hole **散布在記憶體各處**。
- process 到達時，從一個**夠大的 hole** 中配置記憶體給它。

> 📌 投影片例子：**Variable Partition**
>
> | 階段 | 記憶體（high → low） |
> |---|---|
> | 1 | OS、process 5、process 8、process 2 |
> | 2 | process 8 **結束** → 中間出現一個 hole |
> | 3 | process 9 **放進**那個 hole（比 hole 小，剩下一塊小 hole） |
> | 4 | process 5 **結束** → 上面又出現一個 hole |
>
> 記憶體被切成一堆大小不一的 hole。

#### Dynamic Storage-Allocation Problem（動態儲存配置問題）⭐⭐⭐

**如何從一串空洞（free holes）中滿足大小為 n 的請求？**

| 策略 | 中文 | 做法 | 特性 |
|---|---|---|---|
| **First-fit** | 最先適配 | 配置**第一個夠大**的 hole | 找到就停，**最快** |
| **Best-fit** | 最佳適配 | 配置**夠大的 hole 中最小**的 | 要**搜尋整個列表**（除非依大小排序）；產生**最小的剩餘 hole** |
| **Worst-fit** | 最差適配 | 配置**最大**的 hole | 也要**搜尋整個列表**；產生**最大的剩餘 hole**（剩下的還比較有機會能用） |

**模擬結果：first-fit 和 best-fit 在速度和儲存使用率上都比 worst-fit 好**。（first-fit 和 best-fit 的使用率差不多，但 first-fit 通常比較快。）

> 💡 補充例子：記憶體中依序有 4 個 hole：**150K、400K、250K、600K**，來了一個 **220K** 的請求：
>
> | 策略 | 選哪個 hole | 剩下的 hole |
> |---|---|---|
> | First-fit | **400K**（第一個 ≥ 220K） | 180K |
> | Best-fit | **250K**（≥ 220K 中最小的） | 30K |
> | Worst-fit | **600K**（最大的） | 380K |
>
> 接著再來一個 **380K**：
> - First-fit 後的 hole：150、180、250、600 → 選 **600K**，剩 220K。
> - Best-fit 後的 hole：150、400、30、600 → 選 **400K**，剩 20K。
> - Worst-fit 後的 hole：150、400、250、380 → 選 **400K**，剩 20K。
>
> 計算時記得：**每配置一次，hole 列表就要更新**，下一個請求用更新後的列表算。

### 9.2.3 Fragmentation（碎片）⭐⭐⭐

#### External Fragmentation（外部碎片）

- **總共的可用空間夠**滿足一個請求，但這些空間**不連續**——儲存空間被切成**很多小 hole**。
- first-fit 和 best-fit 都會有 external fragmentation。

> 💡 補充：課本提到 **50-percent rule**——用 first-fit 時，統計上每配置 N 個 block，大約會有 0.5N 個 block 因為碎片而浪費，也就是**大約 1/3 的記憶體可能無法使用**。

#### Internal Fragmentation（內部碎片）

- 有時候**追蹤一個 hole 的成本（overhead）會比 hole 本身還大**。
  - 一般做法：把實體記憶體切成**固定大小的 block**，以 block 為單位配置記憶體。
- 結果：**配置的記憶體可能比請求的稍微大一點**。
- 多出來的部分是 **partition 內部沒用到的記憶體** → internal fragmentation。

> 📌 投影片例子：**Memory allocation made in some multiple of bytes**
> 有一個 **18,464 bytes** 的 hole，下一個請求是 **18,462 bytes**。
> 如果剛好配置 18,462，會剩下一個 **2 bytes** 的 hole——而**記錄這個 hole 的資料結構本身就比 2 bytes 大**，不划算。
> 所以乾脆整塊 18,464 bytes 都給它，多出來的 2 bytes 就是 **internal fragmentation**。

> 💡 補充例子：**停車場**
> - External fragmentation：停車場總共空出 3 個車位的長度，但分散在三個地方，一台**大巴士**（需要連續 3 格）還是停不進去。
> - Internal fragmentation：每格車位都是固定大小，一台**機車**停進一個汽車格，車格內剩下的空間別人也不能用。

### Compaction（緊密化、壓縮）⭐⭐

**用 compaction 減少 external fragmentation**：
- **搬移（shuffle）記憶體的內容**，把所有可用空間**集中成一大塊**。
- **只有在 relocation 是動態的、在 execution time 做時，才能 compaction**。
  - 如果位址是動態重定位的，搬移時只要**移動程式和資料**，再**改 base register** 成新的起始位址就好。
  - 如果是 compile-time 或 load-time binding，搬了位置程式就壞了，不能 compaction。
- **Compaction 演算法**決定了 compaction 的成本。

> 📌 投影片例子：**Compaction**
>
> | 原本（位址 K） | 內容 | → | 壓縮後 | 內容 |
> |---|---|---|---|---|
> | 0–400 | OS | | 0–400 | OS |
> | 400–900 | P5 | | 400–900 | P5 |
> | 900–1000 | **hole 100K** | | 900–1600 | P4 |
> | 1000–1700 | P4 | | 1600–1900 | P3 |
> | 1700–2000 | **hole 300K** | | 1900–2560 | **hole 660K** |
> | 2000–2300 | P3 | | | |
> | 2300–2560 | **hole 260K** | | | |
>
> 100K + 300K + 260K = **660K**，三個小 hole 合併成一個大 hole。

> 📌 投影片例子：**Comparison of different ways to compact memory（不同壓縮方式比較）**
>
> 原始配置：OS 0–300、P1 300–500、P2 500–600、**hole 400K** 600–1000、P3 1000–1200、**hole 300K** 1200–1500、P4 1500–1900、**hole 200K** 1900–2100。
>
> | 方式 | 怎麼搬 | 搬移量 | 結果 |
> |---|---|---|---|
> | (1) 全部往上擠 | P3 搬到 600–800、P4 搬到 800–1200 | 200K + 400K = **600K** | hole 900K 在 1200–2100 |
> | (2) 只搬 P4 | P4 搬到 600–1000 | **400K** | hole 900K 在 1200–2100 |
> | (3) 只搬 P3 | P3 搬到 1900–2100 | **200K** | hole 900K 在 600–1500 |
>
> 三種都得到一個 **900K** 的大 hole，但**搬移量差很多**——第 (3) 種最便宜。這就是「compaction 演算法決定成本」的意思。

> 💡 補充：compaction 很耗時（要搬大量資料、搬的時候那些 process 不能跑），而且 I/O 進行中的 process 不能搬（DMA 正在寫它的 buffer）。所以更好的辦法是根本不要求連續——也就是 paging。

### 另一個解法：允許不連續

解決 external fragmentation 的另一個方法：**允許 process 的 logical address space 不連續**，只要實體記憶體有空就可以配置給 process → **Paging（9.3）**。

---

## 9.3 分頁 (Paging)

**Paging** 是一種**允許 process 的 physical address space 不連續**的記憶體管理方法。
- **避免 external fragmentation，也不需要 compaction**。
- **大多數 OS 都使用 paging**。
- 由 **OS 和硬體合作**實作。

- **9.3.1 Basic Method**
- **9.3.2 Hardware Support**
- **9.3.3 Protection**
- **9.3.4 Shared Pages**

> 📌 投影片例子：**冰箱與小豬、小雞**
> 冰箱（**physical memory**）的層架被切成一格一格（**frame**）。小豬（一個 process）被切成 4 塊（**page 0–3**），小雞被切成 2 塊（page 0–1），每一塊都可以放進冰箱**任何一個空格**，不用放在一起。
> 每隻動物都有一張**page table**，記錄「我的第幾塊放在冰箱第幾格」（0 → addr.、1 → addr.、…）。要找回某一塊時，查自己的 page table 就知道去哪一格拿。

### 9.3.1 Paging – Basic Method ⭐⭐⭐

| 概念 | 中文 | 說明 |
|---|---|---|
| **Frame** | 頁框 | **實體記憶體**切成的固定大小 block。大小由**硬體**決定，是 **2 的次方**，通常在 **4 KB 到 1 GB** 之間 |
| **Page** | 頁 | **邏輯記憶體**切成的、**和 frame 一樣大**的 block |
| **Backing store** | 後備儲存區 | 磁碟也切成和 frame 一樣大（或多個 frame 一組 cluster）的 block |

- **OS 追蹤所有空的 frame**。
- 要執行一個 **n 個 page** 的程式，就要找到 **n 個空的 frame** 把程式載入。
- 建立一個 **page table（分頁表）** 把 logical address 轉換成 physical address。
- 仍然有 **internal fragmentation**（最後一頁通常裝不滿）。

> 📌 投影片：**Paging Model of Logical and Physical Memory（Fig. 9.9）**——logical memory 的 page 0、1、2、3 經由 page table（0 → 1、1 → 4、2 → 3、3 → 7）放到 physical memory 的 frame 1、4、3、7。**page 是邏輯的單位，frame 是實體的單位**（page vs. frame）。

### Address Translation Scheme（位址轉換）⭐⭐⭐

CPU 產生的每一個 logical address 都分成兩部分：

| 部分 | 說明 |
|---|---|
| **Page number（p，頁號）** | 當作 page table 的**索引（index）**；page table 中存著每個 page 在實體記憶體中的**基底位址（frame number）** |
| **Page offset（d，頁內偏移）** | 跟基底位址結合，得到送到記憶體單元的**實體位址** |

```
          page number      page offset
         |      p        |      d      |      logical address（共 m bits）
          (m − n) bits       n bits
```

- **page size = 2ⁿ**
- **logical address space = 2ᵐ**
- 所以 **page 數量 = 2ᵐ⁻ⁿ**

> 💡 補充：為什麼 page size 要是 2 的次方？因為這樣**直接把位址的二進位切開**就能得到 p 和 d，不用做除法：p = 位址的高 (m − n) 位、d = 低 n 位。等價於 p = 位址 ÷ page size（取商）、d = 位址 mod page size（取餘數）。

> 📌 投影片例子：**memory address = 第 p 頁、第 d 個 byte**
> page size = 4 bytes（n = 2），**位址 9 = 01001₂** → 前面 **010₂ = 2** 是 page number，後面 **01₂ = 1** 是 offset → **第 2 頁、第 1 個 byte**（從 0 開始數）。

> 📌 投影片例子：**位址位元數與 page size 的關係**
> 4-bit 位址（2⁴ = 16 個位址，0–15）：
>
> | page size | offset bits（n） | page number bits（m − n） | page 數 | 切法 |
> |---|---|---|---|---|
> | **2² = 4 bytes** | 2 | 2 | 4 | 0–3、4–7、8–11、12–15 |
> | **2³ = 8 bytes** | 3 | 1 | 2 | 0–7、8–15 |
>
> 例：位址 13 = 1101₂。page size 4 → page 11₂ = 3、offset 01₂ = 1；page size 8 → page 1₂ = 1、offset 101₂ = 5。

### Paging Hardware（Fig. 9.8）⭐⭐

```
         logical address                    physical address
CPU ──► |  p  |  d  | ──────────────────► |  f  |  d  | ──────► physical memory
           │                                  ▲
           │ p                                │ f
           ▼                                  │
        ┌──────────── page table ─────────────┘
        │ 第 p 個 entry 存著 frame number f
```

步驟：
1. 從 logical address 取出 **p** 和 **d**。
2. 用 **p** 當索引查 **page table**，得到 frame number **f**。
3. **f 接上 d**（f 取代 p）就是 physical address。
   - 等價於：physical address = **f × page size + d**。

### 📌 投影片例子：Paging Example（Fig. 9.10）⭐⭐⭐

- **Memory size：32 bytes**（8 個 frame）
- **Page size：4 bytes**（n = 2）
- Logical memory：16 bytes（4 個 page），內容 a–p

| Page | 內容（logical 位址） | Page table → frame |
|---|---|---|
| 0 | a b c d（0–3） | **5** |
| 1 | e f g h（4–7） | **6** |
| 2 | i j k l（8–11） | **1** |
| 3 | m n o p（12–15） | **2** |

Physical memory：
| Frame | 位址 | 內容 |
|---|---|---|
| 0 | 0–3 | |
| 1 | 4–7 | i j k l |
| 2 | 8–11 | m n o p |
| 3 | 12–15 | |
| 4 | 16–19 | |
| 5 | 20–23 | a b c d |
| 6 | 24–27 | e f g h |
| 7 | 28–31 | |

**📌 投影片算的例子：Logical address 3**
- 3 = **00011₂**（16 bytes logical 用 4 bits 就夠，投影片寫 5 bits 對齊 physical）
- page 0、offset 3
- page 0 → frame 5
- physical = 5 × 4 + 3 = **23** = **10111₂**
- 位址 23 存的是 **d**。

> 💡 補充例子：自己練習
>
> | Logical | p, d | frame | Physical | 內容 |
> |---|---|---|---|---|
> | 0 | 0, 0 | 5 | 5 × 4 + 0 = **20** | a |
> | 4 | 1, 0 | 6 | 6 × 4 + 0 = **24** | e |
> | 9 | 2, 1 | 1 | 1 × 4 + 1 = **5** | j |
> | 13 | 3, 1 | 2 | 2 × 4 + 1 = **9** | n |
> | 15 | 3, 3 | 2 | 2 × 4 + 3 = **11** | p |

### Paging 的特性 ⭐⭐

- **Paging 本身就是一種 dynamic relocation**（每個 logical address 都被硬體對應到某個 physical address，等於每個 page 各有一個 relocation register）。
- **沒有 external fragmentation**：任何空的 frame 都可以配給需要的 process。
- **可能有 internal fragmentation**：
  - 發生在 process 的**最後一個 frame**。
  - **平均每個 process 浪費半個 page**。

#### Page size 的取捨 ⭐

| Page size | 優點 | 缺點 |
|---|---|---|
| **大** | page table entry 少；磁碟 I/O 效率高（一次傳比較多） | **internal fragmentation 大** |
| **小** | internal fragmentation 小 | **page table entry 多（overhead 大）**；磁碟 I/O 效率差 |

- 通常是 **4 KB 或 8 KB**。
- 有些 CPU 和 kernel 甚至**同時支援多種 page size**。

> 💡 補充例子：**internal fragmentation 計算**
> page size = 2,048 bytes，process 大小 = 72,766 bytes。
> 72,766 ÷ 2,048 = 35 個 page 餘 1,086 bytes → 需要 **36 個 frame**，最後一個 frame 只用了 1,086 bytes，
> internal fragmentation = 2,048 − 1,086 = **962 bytes**。
> 最壞情況：process 大小 = n 個 page + 1 byte → 浪費 2,047 bytes（幾乎一整個 frame）。

#### OS 的工作

- OS 管理實體記憶體，必須追蹤**所有空的 frame**：
  - **Frame table（頁框表）**：**每個實體 frame 一個 entry**，記錄它是空的還是被配置了、配給哪個 process 的哪個 page。
  - 要執行 n 個 page 的程式，就要找 n 個空 frame 載入。
- OS 必須控制位址對應：
  - **為每個 process 維護一份 page table 的拷貝**。
  - 設定 page table，讓位址轉換硬體能把 logical address 轉成 physical address。
  - **Paging 會增加 context-switch 的時間**（要換 page table）。

> 💡 補充：**page table 是每個 process 一份**；**frame table 是整個系統一份**。

### 📌 投影片例子：Free Frames Allocation（Fig. 9.11）

| | 配置前 | 配置後 |
|---|---|---|
| free-frame list | 14、13、18、20、15 | **15** |

新 process 有 4 個 page（page 0–3），依序從 free-frame list 拿 frame：

| Page | Frame |
|---|---|
| 0 | **14** |
| 1 | **13** |
| 2 | **18** |
| 3 | **20** |

這就是新 process 的 page table。注意 process 的 page 在記憶體中**完全不連續、也不必依順序**。

### 9.3.2 Hardware Support（硬體支援）⭐⭐

Page table 的硬體實作有好幾種：

| 做法 | 優點 | 缺點 |
|---|---|---|
| **一組專用暫存器（dedicated registers）** | **快** | **只能很小**（register 數量有限） |
| **放在主記憶體中**，由 **PTBR（page-table base register，分頁表基底暫存器）** 指向 | page table 可以**很大**；**換 page table 只要改 PTBR 這一個 register**，大幅減少 context-switch 時間 | **每次存取要兩次記憶體存取**（見下） |

> 📌 投影片圖示：
> - **Dedicated registers 版本**：page table 就在 CPU 裡的 registers。
> - **PTBR 版本**：CPU 中只有一個 PTBR，指向記憶體中的 page table；查表時用 PTBR + p 找到 entry。

#### 問題：兩次記憶體存取

page table 放在主記憶體時，**每一次資料／指令存取都需要 2 次記憶體存取**：
1. 一次讀 **page table**（拿 frame number）；
2. 一次讀真正的**資料／指令**。

→ **太慢**（記憶體存取時間變兩倍）。

#### 標準解法：TLB ⭐⭐⭐

**TLB（Translation Look-aside Buffer，轉譯後備緩衝區）**：一個特殊的、**小而快的查詢用硬體 cache**，**快取部分 page-table entries**。
- **快但貴**。

**TLB 的特性**：
- TLB 是 **associative（關聯式）高速記憶體**。
- 每個 entry 有 **key（page number）** 和 **value（frame number）**。
- 拿一個 item 去查時，**同時和所有 key 比較**（parallel search，平行搜尋）；找到就回傳 value。
- 搜尋**很快（硬體）但很貴**。
- 通常有 **32 到 1024 個 entry**。

> 📌 投影片：**Associative memory – parallel search**
> Address translation (A′, A″)：
> - 如果 **A′（page number）在 associative register 中** → 直接取出 frame number。
> - 否則 → 從記憶體中的 page table 取 frame number。

#### Paging Hardware with TLB（Fig. 9.12）⭐⭐⭐

```
                logical address
CPU ──────────► |  p  |  d  |
                   │
                   ├──► TLB（page no. → frame no.）
                   │      │ TLB hit ──────────────► |  f  |  d  | ──► physical memory
                   │      │ TLB miss                    ▲
                   │      ▼                             │
                   └──► PTBR + p → page table（in memory） ── f ──┘
```

1. 拿 **p** 去查 TLB。
2. **TLB hit**：直接得到 f，組成 physical address。
3. **TLB miss**：去記憶體查 page table 得到 f，**同時把 (p, f) 加進 TLB**，下次就會 hit。

**TLB 的管理**：
- TLB entry 數量有限，需要 **replacement policy（替換策略）**（例如 LRU、round-robin、random），**由硬體或 OS** 維護。
- **Context switch 時**（換了一個新的 page table），**TLB 必須被 flush（清除）**，避免用到上一個 process 的錯誤轉換。
- 有些 TLB 在每個 entry 存 **ASID（address-space identifier，位址空間識別碼）**：
  - ASID **唯一識別每個 process**，用來提供該 process 的**位址空間保護**。
  - 讓 TLB **可以同時存放好幾個不同 process 的 entry**，context switch 時**不用 flush**。
  - 查 TLB 時，除了 page number 要相同，**ASID 也要和目前 process 相同**才算 hit。

> 📌 投影片圖示：Paging Hardware with TLB，TLB 的每個 entry 多了一欄 **ASID**。

> 💡 補充：有些 TLB entry 可以被 **wired down（固定）**，不會被替換，通常是 kernel 程式碼的 entry。

#### Effective Memory-Access Time（EAT，有效記憶體存取時間）⭐⭐⭐

- 現代硬體中，**TLB lookup 是指令 pipeline 的一部分**，基本上**不增加效能成本**。
- **Hit ratio（命中率，α）**：page number **在 TLB 中被找到的機率**。
- 假設：記憶體存取時間 = **ma**；hit ratio = **α**；TLB 查詢時間 **ε = 0**。

**EAT = (ma) × α ＋ (2ma) × (1 − α)**

```
EAT = (ma)α  +  (2ma)(1 − α)
      └TLB hit┘  └─TLB miss─┘
```

- **TLB hit**：只要 1 次記憶體存取（拿資料）。
- **TLB miss**：要 2 次記憶體存取（查 page table ＋ 拿資料）。

> 📌 投影片例子：
>
> | ma | ε | hit ratio | EAT | 變慢 |
> |---|---|---|---|---|
> | 10 ns | 0 | **80%** | 10 × 0.8 + 20 × 0.2 = **12 ns** | 10 → 12，**慢了 20%** |
> | 10 ns | 0 | **99%** | 10 × 0.99 + 20 × 0.01 = **10.1 ns** | 10 → 10.1，**只慢 1%** |

> 💡 補充：**如果 TLB 查詢時間 ε 不是 0**（舊版課本的公式），每次存取都要先查一次 TLB：
>
> **EAT = (ε + ma) × α ＋ (ε + 2ma) × (1 − α)**
>
> 例：ma = 100 ns、ε = 20 ns、α = 0.8 → EAT = 120 × 0.8 + 220 × 0.2 = 96 + 44 = **140 ns**。
> 注意兩個公式的差別：**題目有給 ε（TLB 查詢時間）就要加進去**，沒給就當 0。

> 💡 補充：**多層 page table 時**（9.4.1），TLB miss 要查好幾層，例如二層 page table 的 miss 要 3 次記憶體存取：EAT = ma × α + 3ma × (1 − α)。這也是為什麼 TLB 的 hit ratio 那麼重要。

### 9.3.3 Protection（保護）⭐⭐

Paging 環境下的記憶體保護是靠**每個 frame 附帶的 protection bits（保護位元）**：
- **Read/Write、Read-only、Execution-only**
- 這些 bit 通常**存在 page table 中**。
- 違規的存取會造成**硬體 trap 給 OS**（memory-protection violation，記憶體保護違規）。

#### Valid-Invalid Bit（有效-無效位元）⭐⭐

**page table 的每個 entry 附帶一個 valid-invalid bit**（Fig. 9.13）：

| 值 | 意義 |
|---|---|
| **valid（v）** | 這個 page **在 process 的 logical address space 中**，是**合法的** page |
| **invalid（i）** | 這個 page **不在** process 的 logical address space 中 |

- **OS 為每個 page 設定這個 bit**，允許或禁止存取該 page。
- 非法位址會造成硬體 **trap 給 OS**。

#### PTLR（Page-Table Length Register，分頁表長度暫存器）

- 有些系統提供硬體 **PTLR**，**記錄 page table 的大小**。
- **每個 logical address 都要和它比較**，確認位址在 process 的合法範圍內。

> 💡 補充：很多 process 只用到位址空間的一小部分，如果為每個可能的 page 都建 entry 很浪費。有了 PTLR，page table 只要建到 process 實際用到的長度。

> 📌 投影片例子：**Valid or invalid bit in a page table（Fig. 9.13）**
> 系統有 14-bit 位址空間（0–16383），page size = **2 KB**，程式只用到 **0 到 10468**。
>
> | Page | frame | valid/invalid |
> |---|---|---|
> | 0 | 2 | v |
> | 1 | 3 | v |
> | 2 | 4 | v |
> | 3 | 7 | v |
> | 4 | 8 | v |
> | 5 | 9 | v |
> | 6 | 0 | **i** |
> | 7 | 0 | **i** |
>
> page 0–5 對應位址 0–12287（6 × 2048 − 1），所以 page 0–5 是 valid；page 6、7 是 invalid，存取就 trap。
>
> 💡 補充：注意程式只到 **10468**，但 page 5 涵蓋到 **12287**——**10469 到 12287 的位址雖然不屬於程式，卻因為 page 5 是 valid 而可以存取**。這是 page 粒度造成的問題，也是 **internal fragmentation** 的表現。

### 9.3.4 Shared Pages（共享頁）⭐⭐

Paging 的另一個好處是可以**共享共同的程式碼**——共享的程式碼必須是**唯讀的 reentrant code**。

- **Reentrant code（可重入碼，又稱 pure code，純碼）**：**non-self-modifying code（不會修改自己的程式碼）**，執行期間**永遠不會改變**。
- 共享的程式碼（例如 **compilers、window systems、run-time libraries、database systems**）**在實體記憶體中只需要一份**。
- 有些 OS 用 shared pages 來實作 **shared memory**（第 3 章的 IPC）。

> 📌 投影片例子：**Shared Pages Example（Fig. 9.14）**
> process P1、P2、P3 都使用標準 C 函式庫 **libc**（libc 1–4 四個 page）。三個 process 的 page table 中，libc 1–4 都指向**同一組 frame**，實體記憶體中只放**一份** libc。每個 process 自己的資料（data）則放在不同的 frame。

> 💡 補充例子：假設 40 個使用者同時用 text editor，editor 程式碼 150 KB、每人資料 50 KB。
> - 不共享：40 × (150 + 50) = **8,000 KB**
> - 共享程式碼：150 + 40 × 50 = **2,150 KB**
>
> 共享的前提是**程式碼不能被修改**，每個 process 的**資料仍然要各自一份**。

---

## 9.4 Page Table 的結構 (Structure of the Page Table)

常見的 page table 結構：
- **9.4.1 Hierarchical Paging（階層式分頁）**
- **9.4.2 Hashed Page Tables（雜湊分頁表）**
- **9.4.3 Inverted Page Tables（反轉分頁表）**
- **9.4.4 Oracle SPARC Solaris**

### 9.4.1 Hierarchical Paging（階層式分頁）⭐⭐⭐

**問題**：大多數現代電腦支援很大的 logical address space（**2³² 到 2⁶⁴**），**page table 會變得非常大**。

> 📌 投影片例子：**32-bit logical address、page size = 4 KB（2¹²）**
> - entry 數 = 2³² ÷ 2¹² = **2²⁰ ≈ 1 million（約一百萬）**
> - 如果每個 entry 4 bytes → **每個 process 的 page table 要 4 MB**
>
> 而且這 4 MB 必須是**連續的**記憶體。

**解法**：**把 page table 切成小塊**，不要求 page table 在主記憶體中連續配置。
→ **Two-level paging（二層分頁）**：**page table 本身也被分頁**（Fig. 9.15）。例如 Pentium II、VAX 架構。

> 📌 投影片圖示：page table 太大時 → **把 page table 本身也切成 page**，放在 RAM 各處，再用一個 **outer page table（外層分頁表）** 記錄「page table 的每一頁放在哪裡」。

> 📌 投影片：**Two-Level Page-Table Scheme（Fig. 9.15）**——outer page table 的 entry 指向 page table 的某一頁（page of page table），那一頁的 entry 再指向 memory 中真正的 frame（例如 1、500、100、708、929、900）。

#### Two-Level Paging Example ⭐⭐⭐

32-bit 機器、4 KB page size，logical address 這樣切：

```
         page number             page offset
      |   p1    |   p2    |        d         |
          10        10            12
```

| 欄位 | 位元數 | 說明 |
|---|---|---|
| **p1** | 10 | **outer page table** 的索引 |
| **p2** | 10 | 在 **inner page table 的那一頁**中的位移（displacement） |
| **d** | 12 | page offset（4 KB = 2¹²） |

（page table entry = 4 bytes，用在 **Pentium II**）

> 💡 補充：為什麼是 10 + 10？page table 的一頁 = 4 KB，每個 entry 4 bytes → 一頁可以放 4096 ÷ 4 = **1024 = 2¹⁰** 個 entry，所以 p2 用 10 bits；剩下 32 − 12 − 10 = 10 bits 給 p1。**outer page table 剛好也是 1024 個 entry × 4 bytes = 4 KB，一頁就放得下**。

**Address Translation for a Two-Level 32-bit Paging Architecture（Fig. 9.16）**：
```
logical address: | p1 | p2 | d |
   p1 ──► outer page table[p1] ──► 找到「page of page table」
   p2 ──► page of page table[p2] ──► frame f
   d  ──► f 接上 d ──► physical memory
```

> 💡 補充例子：logical address = **0x00403ABC**（32 bits）
> - 二進位：0000 0000 0100 0000 0011 1010 1011 1100
> - p1 = 前 10 bits = 0000000001 = **1**
> - p2 = 中間 10 bits = 0000000011 = **3**
> - d = 後 12 bits = 1010 1011 1100 = **0xABC**
> → 查 outer page table 第 1 個 entry → 找到 inner page table 的那一頁 → 查第 3 個 entry 得到 frame → 加上 offset 0xABC。
>
> 這種由外往內查的方式也叫 **forward-mapped page table**。

> 💡 補充：**二層的好處**是 inner page table 的頁**只有用到時才需要配置**。一個只用到位址空間頭尾一點點的 process，outer page table 大部分 entry 是空的，對應的 inner page 根本不用建，省下大量記憶體。

#### 更多層 ⭐

對於很大的 logical address space，需要**更多層**。

> 📌 投影片例子：**3-level paging scheme（64-bit logical address space）**
>
> ```
> | 2nd outer page | outer page | inner page | offset |
> |      p1        |     p2     |     p3     |   d    |
> |      32        |     10     |     10     |   12   |
> ```
> 2⁶⁴ ÷ 2¹² = 2⁵²，即使分成三層，最外層的 p1 仍然有 **32 bits**（2³² 個 entry × 4 bytes = 16 GB）——還是太大。

- **每一層都是記憶體中一個獨立的表**，所以把 logical address 轉成 physical address **需要更多次記憶體存取**（n 層 → TLB miss 時要 n + 1 次）。

> 💡 補充：所以 64-bit 架構通常**不會**只用階層式 page table，而是改用 hashed 或 inverted page table，或者（像 x86-64）**實際上只用 48 bits**（見 9.6.2）。

### 9.4.2 Hashed Page Tables（雜湊分頁表）⭐⭐

- 常用在處理**大於 32 bits** 的位址空間。
- **Virtual page number 經過 hash（雜湊）後放進 page table**。page table 的每個 entry 是一條**鏈結串列（chain）**，存放所有 hash 到同一個位置的元素。
- 每個元素有三個欄位：
  1. **virtual page number**
  2. 對應的 **page frame 的值**
  3. 指向串列中**下一個元素的指標**
- 查詢時：把 virtual page number 和 chain 中的元素逐一**比較**，找到相符的就取出對應的 **physical frame**。

> 📌 投影片：**Hashed Page Table（Fig. 9.17）**
> logical address 的 **p** 經過 **hash function** 得到 hash table 的位置 → 沿著 chain 比較 virtual page no.（p 和 q 不符、繼續；p 相符）→ 取出 physical frame no. **r** → physical address = **r 接上 d**。

> 💡 補充：hashed page table 的大小跟**實際用到的 page 數**有關，而不是跟位址空間大小有關，所以很適合 64-bit 這種位址空間巨大、但實際用得很少的情況。變形 **clustered page table**：每個 entry 對應好幾個連續的 page（例如 16 個），適合**稀疏（sparse）**的位址空間。

### 9.4.3 Inverted Page Tables（反轉分頁表）⭐⭐⭐

**問題**：通常**每個 process 都有一份 page table**，每份可能有**數百萬個 entry** → 消耗大量實體記憶體。

**解法：Inverted page table**
- **整個系統只有一張** inverted page table。
- **每個實體 frame（real page）只有一個 entry**。
- 每個 entry 存放：**存在這個實體位置的 page 的 virtual address**，以及**擁有這個 page 的 process** 的資訊。
  - 例如每個 entry 是 **(process id, virtual address)**。

> 📌 投影片例子：**冰箱版 inverted page table**
> 小雞（C）的 page table：0 → 5、1 → 1；小豬（P）的 page table：0 → 0、1 → 2、2 → 6、3 → 4。
> 換成「**以冰箱格子為主**」的表，冰箱有幾格就有幾個 entry：
>
> | Frame | Inverted page table entry |
> |---|---|
> | 0 | (P, 0) |
> | 1 | (C, 1) |
> | 2 | (P, 1) |
> | 3 | （空） |
> | 4 | (P, 3) |
> | 5 | (C, 0) |
> | 6 | (P, 2) |
>
> 原本是「每隻動物一張表」，現在變成「**整台冰箱一張表**」，表的大小只跟冰箱格數有關。

#### Address Translation in an Inverted Page Table（Fig. 9.18）⭐⭐

- **Virtual address**：**<process-id, page-number, offset>**
- **Inverted page-table entry**：**<process-id, page-number>**

```
logical address: | pid | p | d |
       search inverted page table for (pid, p)
       ──► 在第 i 個 entry 找到 ──► physical address = | i | d |
```

- 拿 (pid, p) 去**搜尋**整張 inverted page table。
- 如果在**第 i 個 entry** 找到，**i 就是 frame number**，physical address = **(i, d)**。
- 找不到 → 非法存取。

> ⭐ 關鍵：一般 page table 是用 **p 當索引**直接取出 f；inverted page table 是**搜尋**表格，**找到的位置 i 就是 frame number**。

#### Inverted Page Table 的優缺點 ⭐

- 用在 **64-bit UltraSPARC、PowerPC、IBM RT**。
- **優點**：**減少**存放 page table 所需的記憶體。
- **缺點**：page reference 發生時**搜尋表格的時間增加**（表格是依實體位址排序的，但查詢是用虛擬位址，可能要搜尋整張表）。
- **改善**：
  - 用 **hash table** 把搜尋限制在**一個或最多幾個** entry。
  - 用 **TLB** 存放最近找到的 entry，提升效能。

> 💡 補充：inverted page table 的另一個缺點是**很難實作 shared pages**——因為每個 frame 只有一個 entry，只能記錄一個 (pid, virtual address)，沒辦法讓多個 process 的不同 virtual address 對應到同一個 frame。

### 9.4.4 Oracle SPARC Solaris ⭐

一個**現代 64-bit OS** 搭配**緊密整合的硬體**的例子，目標是**效率高、overhead 低**。
- **以 hashing 為基礎**，但更複雜。
- **兩張 hash table**：
  - **一張給 kernel**，**一張給所有 user process**。
  - 每張都負責把記憶體位址從 virtual 對應到 physical。
- 每個 entry 代表**一段連續的已映射虛擬記憶體區域**，
  - 比**每個 page 一個 hash entry** 更有效率。
- 每個 entry 有 **base address（基底位址）** 和 **span（跨度，這個 entry 代表幾個 page）**。

**TLB 與 TSB**：
- **TLB** 存放 **TTE（translation table entries，轉譯表項目）** 供硬體快速查詢。
- **TSB（translation storage buffer，轉譯儲存緩衝區）** 存放 TTE 的 cache，**每個最近存取過的 page 一個 entry**。

**查詢流程** ⭐：
1. Virtual address 引用 → **搜尋 TLB**。
2. **TLB miss** → 硬體**走訪（walk）記憶體中的 TSB**，找對應的 TTE。
   - **找到** → CPU 把 TSB entry **複製到 TLB**，轉換完成。
   - **找不到** → **中斷 kernel**，由 kernel 搜尋 **hash table**。
3. Kernel 從適當的 hash table **建立一個 TTE**，存進 **TSB**；中斷處理程序把控制權還給 **MMU**，由 MMU 完成位址轉換。

> 💡 補充：可以把它看成**三層 cache**：TLB（硬體、最快）→ TSB（記憶體中、硬體走訪）→ hash table（kernel 軟體處理、最慢）。

---

## 9.5 Swapping（置換）

### 概念 ⭐⭐

- Process 可以**暫時被換出（swap out）** 記憶體到 **backing store（後備儲存區）**，之後再**換回（swap in）** 記憶體繼續執行。
  - 用來**釋放大量記憶體**。
- **Backing store**：**快速的磁碟**，要**夠大**，能放下所有使用者的所有記憶體映像（memory image）的拷貝，而且必須能**直接存取（direct access）** 這些映像。

> 📌 投影片例子：**什麼時候要 swap？**
> 1. **When free memory is not enough!**（可用記憶體不夠時）——Job 1–4 在記憶體中，空間不夠，把 Job 3 換到 swap area。
> 2. **When a higher-priority process is ready to run!**（更高優先權的 process 要執行時）——把低優先權的 Job 換出去，讓出空間給高優先權的。

> 📌 投影片：**Swapping of two processes using a disk as a backing store（Fig. 9.19）**——OS 把 process P1 **swap out** 到 backing store，把 process P2 **swap in** 到 user space。

**Swap 的時間**：
- swap 時間的**主要部分是 transfer time（傳輸時間）**；**總傳輸時間和 swap 的記憶體量成正比**。

> 💡 補充例子：process 大小 100 MB，磁碟傳輸率 50 MB/s → 換出要 2 秒、換回也要 2 秒，總共 **4 秒**。這比一般 CPU time slice 長太多了，所以**整個 process 一起 swap 很昂貴**。

### Swapping with Paging（Fig. 9.20）⭐⭐

- 大多數系統（包括 **Linux** 和 **Windows**）現在使用 swapping 的一種**變形**：**以 page 為單位 swap**，而不是整個 process。
  - **Page out（頁面換出）**：把一個 page 從記憶體移到 backing store。
  - **Page in（頁面換入）**：把一個 page 從 backing store 移回記憶體。

> 📌 投影片圖示：main memory 中有 process A（page a–e）和 process B（page f–j）；process A 的 b、c、e 被 **page out** 到 backing store；process B 的 f、h、j 被 **page in** 回記憶體。

> 💡 補充：
> - **只換一部分 page** 比換整個 process 快得多，這也是第 10 章 **virtual memory（虛擬記憶體）** 的基礎（demand paging）。
> - **行動裝置通常不支援 swapping**：flash 記憶體寫入次數有限、空間小、傳輸慢。iOS 會要求 app 主動釋放記憶體，不肯的就被終止；Android 會在記憶體不足時終止 process（先把狀態存起來，之後可以快速重新啟動）。

---

## 9.6 例子：Intel 32 與 64 位元架構

- **Paging** 和 **segmentation（分段）** 各有優缺點。
- **Intel Pentium 架構同時支援純 segmentation，以及 segmentation with paging（分段加分頁）**。
- IA-32 的 logical → physical 轉換：

> 📌 投影片：**IA-32 address translation**
> ```
> CPU ──logical address──► segmentation unit ──linear address──► paging unit ──physical address──► physical memory
> ```
> 先經過 **segment translation（分段轉換）** 得到 **linear address（線性位址）**，再經過 **two-level paging（二層分頁）** 得到 physical address。

> 💡 補充：**Segmentation** 是另一種記憶體管理方式，把程式依**邏輯單位**（程式碼、資料、堆疊……）切成大小不一的 **segment**；paging 則是切成**固定大小**的 page。本章投影片只在 Intel 的例子中提到 segmentation。

### 9.6.1.1 IA-32 Segmentation ⭐

**Logical address 是一組 (selector, offset)**：

| 欄位 | 位元數 | 說明 |
|---|---|---|
| **Selector（選擇器）** | **16 bits** | 包含 **13-bit 的 segment number（s）**、**1-bit 的 descriptor table indicator（g）**、**2-bit 的 protection（p）** |
| **Offset（偏移）** | **32 bits** | 在 segment 中的位置 |

```
selector:  |   s   | g | p |
               13    1   2
```

> 📌 投影片：**IA-32 Segmentation**——selector 指到 **descriptor table（描述符表）** 中的一個 **segment descriptor（段描述符）**，descriptor 中的基底位址加上 offset，得到 **32-bit linear address**。

> 💡 補充：g bit 決定要查哪一張 descriptor table——**LDT（local descriptor table，每個 process 私有的 segment）** 或 **GDT（global descriptor table，所有 process 共享的 segment）**。p 是保護等級（0–3，0 最高權限，kernel 用）。

### 9.6.1.2 IA-32 Paging ⭐⭐

- 使用 **segmentation with paging** 做記憶體管理，採用**二層分頁**。
- **32-bit linear address（4-KB pages）**：

```
       page number          page offset
    |   p1    |   p2    |        d        |
        10        10            12
```

> 📌 投影片：**Paging in IA-32 Architecture**
> - **4-KB page**：linear address 切成 **page directory（bits 31–22）**、**page table（bits 21–12）**、**offset（bits 11–0）**。**CR3 register** 指向目前 process 的 **page directory**；page directory 的 entry 指向 page table，page table 的 entry 指向 4-KB page。
> - **4-MB page**：如果 page directory entry 的 **Page Size flag** 被設定，就**跳過 page table**，直接指向一個 **4-MB 的 page**；這時 linear address 只切成 **page directory（bits 31–22）** 和 **offset（bits 21–0，22 bits）**。

> 💡 補充：**CR3 就是 IA-32 的 PTBR**（9.3.2）。context switch 時換掉 CR3 就等於換掉整個 page table。

### Intel IA-32 Page Address Extension（PAE，實體位址延伸）⭐

- 32-bit 位址只能存取 **4 GB**，這個限制讓 Intel 設計了 **PAE**，讓 **32-bit 的應用程式能存取超過 4 GB 的記憶體空間**。
  - Paging 變成**三層**。
  - **最上面 2 bits** 指向 **page directory pointer table（頁目錄指標表）**。
  - **page directory 和 page table 的 entry 變成 64 bits**。
  - 淨效果：**位址空間增加到 36 bits——64 GB 的實體記憶體**。

> 📌 投影片：**Intel IA-32 Page Address Extensions**
> ```
> | page directory pointer | page directory | page table |  offset  |
> |       31–30（2）       |   29–21（9）   | 20–12（9） | 11–0（12）|
> ```
> CR3 → page directory pointer table → page directory → page table → 4-KB page。

> 💡 補充：為什麼中間變成 **9 bits**？entry 從 4 bytes 變成 **8 bytes**，一頁 4 KB 只能放 4096 ÷ 8 = **512 = 2⁹** 個 entry。2 + 9 + 9 + 12 = 32 bits。
> **注意**：PAE 讓**實體**位址變成 36 bits（可以裝 64 GB RAM），但每個 process 的**虛擬（線性）**位址仍然是 32 bits（4 GB）。

### 9.6.2 x86-64 ⭐

- **目前這一代的 Intel x86 架構**。
- 64 bits 是**非常龐大的（ginormous）**位址空間（> 16 exabytes）。
- **實務上只實作 48-bit 定址**：
  - page size 有 **4 KB、2 MB、1 GB** 三種。
  - **四層 paging 階層**。
- 也可以用 **PAE**，讓**虛擬位址 48 bits、實體位址 52 bits**。

> 💡 補充：48-bit 虛擬位址、4-KB page 的切法：
> ```
> | unused | page map level 4 | page directory pointer table | page directory | page table | offset |
> | 63–48  |      47–39       |            38–30             |     29–21      |   20–12    |  11–0  |
> |  16    |        9         |              9               |       9        |     9      |   12   |
> ```
> 9 + 9 + 9 + 9 + 12 = 48。2⁴⁸ = **256 TB** 的虛擬位址空間；2⁶⁴ ≈ 1.8 × 10¹⁹ bytes = **16 EB**。

---

## 9.7 例子：ARMv8 架構

- **行動平台的主流晶片**（例如 **Apple iOS** 和 **Google Android** 裝置）。
- 現代、**節能（energy efficient）** 的 **64-bit ARMv8**。
- Page size：**4 KB、16 KB、64 KB**。
- 更大的記憶體區塊稱為 **region（區域）**：**2 MB、1 GB、32 MB、512 MB**。
- 4 KB 和 16 KB 的 page：**最多四層 paging**。
- 64 KB 的 page：**最多三層 paging**。

> ⚠️ 投影片第 116 頁最後一行寫「For 64 KB and 16KB pages, up to three-level paging」，16 KB 同時出現在「四層」和「三層」兩行。課本的說法是 **4 KB 和 16 KB 用最多四層、64 KB 用最多三層**。

> 📌 投影片：**ARM four-level hierarchical paging**（4-KB granule）
> ```
> | level 0 index | level 1 index | level 2 index | level 3 index | offset |
> ```
> **TTBR register（translation table base register）** 指向 **level 0 table** → level 1 table → level 2 table → level 3 table → **4-KB page**。
> - 如果在 **level 1** 就停下來，可以直接對應到一個 **1-GB region**；
> - 如果在 **level 2** 停下來，可以對應到一個 **2-MB region**。

> 💡 補充：
> - **TTBR 就是 ARM 版的 PTBR／CR3**。
> - 用 4-KB granule、48-bit 位址時，每層 index 是 9 bits：9 + 9 + 9 + 9 + 12 = 48，跟 x86-64 一樣。
> - 1-GB region：offset 是 level 2 + level 3 + offset = 9 + 9 + 12 = 30 bits = 1 GB。2-MB region：offset = 9 + 12 = 21 bits = 2 MB。
> - ARM 的 TLB 分兩層：每個 core 有**micro TLB**（指令、資料各一個），加上一個**main TLB**；micro TLB miss 才查 main TLB，再 miss 才由硬體走訪 page table。micro TLB 也支援 ASID。

---

## 計算題整理

> 💡 補充：本章考題最常出這幾類計算，整理在一起方便複習。

### 1. 位址切割（p 與 d）⭐⭐⭐

- page size = 2ⁿ → **offset d 用 n bits**
- logical address 共 m bits → **page number p 用 m − n bits**，page 數 = 2ᵐ⁻ⁿ
- **p = ⌊address ÷ page size⌋**、**d = address mod page size**
- **physical address = f × page size + d**

| 例子 | page size | 位址 | p | d |
|---|---|---|---|---|
| 投影片 Fig. 9.10 | 4 B | 3 | 0 | 3 |
| 投影片 | 4 B | 9 | 2 | 1 |
| 💡 補充 | 1 KB（1024） | 2500 | 2 | 452（2500 − 2048） |
| 💡 補充 | 4 KB | 0x12345678 | 0x12345 | 0x678（十六進位直接切後 3 位） |

### 2. Page table 大小 ⭐⭐⭐

**entry 數 = logical address space ÷ page size；table 大小 = entry 數 × 每個 entry 大小**

| 位址空間 | page size | entry 數 | entry 大小 | page table 大小 |
|---|---|---|---|---|
| 32 bits | 4 KB | 2²⁰ | 4 B | **4 MB**（投影片） |
| 32 bits | 8 KB | 2¹⁹ | 4 B | 2 MB（💡 補充） |
| 64 bits | 4 KB | 2⁵² | 8 B | 2⁵⁵ B = 32 PB（💡 補充，根本放不下 → 要用多層或 hashed／inverted） |

### 3. 多層 page table 的位元切法 ⭐⭐

**一頁能放的 entry 數 = page size ÷ entry 大小**，這決定每層用幾個 bits。

| 架構 | 切法 | 說明 |
|---|---|---|
| 32-bit、4 KB、entry 4 B | 10 / 10 / 12 | 投影片（Pentium II、IA-32） |
| 64-bit、4 KB | 32 / 10 / 10 / 12 | 投影片的三層例子 |
| IA-32 PAE | 2 / 9 / 9 / 12 | entry 8 B → 一頁 512 個 |
| x86-64（48 bits） | 9 / 9 / 9 / 9 / 12 | 四層 |

### 4. EAT ⭐⭐⭐

| 情況 | 公式 |
|---|---|
| 沒有 TLB、單層 page table | EAT = **2 ma** |
| 有 TLB、ε = 0（投影片） | EAT = **ma × α + 2ma × (1 − α)** |
| 有 TLB、TLB 查詢 ε（💡 補充） | EAT = **(ε + ma) × α + (ε + 2ma) × (1 − α)** |
| 有 TLB、k 層 page table（💡 補充） | EAT = **ma × α + (k + 1) ma × (1 − α)** |

### 5. Internal fragmentation ⭐

**所需 frame 數 = ⌈process 大小 ÷ page size⌉；浪費 = frame 數 × page size − process 大小**

### 6. First／Best／Worst fit ⭐⭐

依序處理每個請求，**每次配置後更新 hole 列表**。first-fit 從頭找第一個夠大的；best-fit 找夠大中最小的；worst-fit 找最大的。

---

## 重點整理

### 記憶體管理方法演進 ⭐

| 方法 | 是否連續 | External frag. | Internal frag. | 硬體 |
|---|---|---|---|---|
| 單一 base／limit | 連續 | 有 | 無（或很少） | base、limit registers |
| Variable partition | 連續 | **有** → 需要 compaction | 少量（以 block 配置時） | relocation、limit registers |
| **Paging** | **不連續** | **無** | **有**（平均半頁） | page table、MMU、TLB |

### Page table 結構比較 ⭐⭐

| 結構 | 想法 | 優點 | 缺點 | 例子 |
|---|---|---|---|---|
| **單層** | p 直接當索引 | 簡單、查一次 | 位址空間大時表太大 | — |
| **Hierarchical** | page table 也分頁 | 不需連續、不用的部分可以不建 | 每多一層多一次記憶體存取 | Pentium II（2 層）、IA-32、x86-64（4 層）、ARMv8 |
| **Hashed** | virtual page number 雜湊 + chain | 適合 > 32 bits、稀疏空間 | hash 碰撞要走 chain | 64-bit 系統、SPARC Solaris |
| **Inverted** | 整個系統一張、每個 frame 一個 entry | **省記憶體** | **搜尋慢**（用 hash、TLB 改善）；難共享 | UltraSPARC、PowerPC、IBM RT |

### 必背結論

1. **Base／limit register 的載入是特權指令**，只有 OS 能做；kernel mode 下 OS 可存取所有記憶體。
2. **Address binding 三時機**：compile time（absolute code，位置變了要重編）、load time（relocatable code）、**execution time（需要 MMU，大多數 OS 用）**。
3. **Logical = virtual，由 CPU 產生**；**physical 由記憶體單元看到**。只有 execution-time binding 兩者才不同。
4. **MMU** 是硬體；最簡單的是 relocation register：**physical = logical + relocation**（例：346 + 14000 = 14346）。
5. **Dynamic loading** 不需要 OS 支援；**dynamic linking（stub、shared library）** 通常需要 OS 幫忙。
6. **First-fit 與 best-fit 比 worst-fit 好**（速度與使用率）。
7. **External fragmentation**：總空間夠但不連續 → compaction（需 execution-time binding）或 paging。**Internal fragmentation**：配置的比要的多。
8. **Paging**：frame（實體）＝ page（邏輯）大小，2 的次方；**沒有 external fragmentation**，有 internal（平均半頁）。
9. **page table 放記憶體要兩次存取** → 用 **TLB**（associative、parallel search、32–1024 entries）。Context switch 要 **flush TLB**，除非有 **ASID**。
10. **EAT = ma·α + 2ma·(1 − α)**；hit ratio 80% → 慢 20%，99% → 慢 1%。
11. **Protection bits**（R/W、RO、X）與 **valid-invalid bit** 放在 page table；**PTLR** 記錄 page table 長度。
12. **Shared pages** 只能共享 **reentrant（pure）code**。
13. **32-bit、4KB page、4B entry → 2²⁰ entries、4 MB page table** → 用 **two-level paging（10/10/12）**。
14. **Inverted page table**：整個系統一張、一個 frame 一個 entry、(pid, page) → **省記憶體但搜尋慢**。
15. **Swapping** 的主要成本是 **transfer time**；現代系統改用 **swapping with paging（page in／page out）**。
16. **IA-32**：segmentation（selector 16 = 13 + 1 + 2、offset 32）+ 二層 paging（10/10/12）；**PAE → 3 層、36-bit 實體、64 GB**。**x86-64**：48-bit、4 層、4KB／2MB／1GB page。**ARMv8**：4KB／16KB／64KB page，最多四層。

---

## 容易混淆的觀念對照

| 比較 | A | B |
|---|---|---|
| **Logical vs. Physical address** | CPU 產生，又叫 virtual address | 記憶體單元看到的 |
| **Base register vs. Limit register** | 最小的合法實體位址（起點） | 合法範圍的**大小** |
| **Base＋limit（9.1.1）vs. Relocation＋limit（9.2.1）** | CPU 給 physical address，檢查 base ≤ addr < base + limit | CPU 給 logical address，檢查 addr < limit，再加 relocation |
| **Compile vs. Load vs. Execution time binding** | 絕對碼，位置變要重編 | 可重定位碼，載入時決定 | 執行時由 MMU 對應，可搬移 |
| **Dynamic loading vs. Dynamic linking** | 用到才**載入**；不需 OS 支援 | 執行時才**連結**（stub）；通常需 OS 支援 |
| **Static vs. Dynamic linking** | 函式庫合併進執行檔，每個程式一份 | 執行時才連結，多個程式共用一份 shared library |
| **External vs. Internal fragmentation** | hole 太分散，總和夠但不連續 | 配置單位內部沒用到的空間 |
| **First vs. Best vs. Worst fit** | 第一個夠大的（最快） | 夠大中最小的（剩最小） | 最大的（剩最大） |
| **Page vs. Frame** | **邏輯**記憶體的固定大小 block | **實體**記憶體的固定大小 block |
| **Page table vs. Frame table** | **每個 process 一份**，page → frame | **整個系統一份**，記錄每個 frame 的使用狀況 |
| **PTBR vs. PTLR** | page table 在記憶體中的**起始位址** | page table 的**長度** |
| **TLB hit vs. miss** | 1 次記憶體存取 | 2 次（單層 page table） |
| **TLB flush vs. ASID** | context switch 時清空 TLB | entry 標記是哪個 process 的，不用清空 |
| **Protection bits vs. Valid-invalid bit** | 讀／寫／執行權限 | 這個 page 是否在 process 的位址空間中 |
| **Hierarchical vs. Hashed vs. Inverted** | 多層表，由外往內查 | 雜湊 + chain | 一個 frame 一個 entry，用 (pid, p) 搜尋 |
| **一般 page table vs. Inverted page table** | 每個 process 一張；用 p 當**索引** | 整個系統一張；**搜尋**到的位置 i 就是 frame |
| **Swapping vs. Swapping with paging** | 整個 process 換出／換入 | 以 page 為單位 page out／page in |
| **Segmentation vs. Paging** | 依邏輯單位切，大小不一 | 固定大小切 |
| **CR3 vs. TTBR vs. PTBR** | Intel 的 page directory 基底暫存器 | ARM 的 translation table 基底暫存器 | 課本的通稱 |

---

## 作業（Homework）

> 本章投影片沒有附作業。

> 💡 可以拿來自我練習的題型（見上面的[計算題整理](#計算題整理)）：給 page size 和位址算 p、d 與 physical address；給位址空間與 entry 大小算 page table 大小；二層 page table 的位元切法；給 ma、α（和 ε）算 EAT；給一串 hole 用 first／best／worst fit 配置；算 internal fragmentation。

---

## 英中詞彙總表

### A–C

| English | 中文 | 補充 |
|---|---|---|
| absolute address | 絕對位址 | 例：74014 |
| absolute code | 絕對碼 | compile-time binding 產生 |
| address binding | 位址繫結 | |
| address translation | 位址轉換 | |
| address-space identifier (ASID) | 位址空間識別碼 | TLB entry 標記 process |
| addressing error | 定址錯誤 | 超出範圍時 trap |
| associative memory | 關聯式記憶體 | TLB，平行搜尋 |
| backing store | 後備儲存區 | swap 用的快速磁碟 |
| bare machine | 裸機 | |
| base register | 基底暫存器 | 最小合法實體位址 |
| best-fit | 最佳適配 | 夠大中最小的 hole |
| clustered page table | 叢集分頁表 | hashed 的變形 |
| compaction | 緊密化、壓縮 | 合併 hole |
| compile time | 編譯時 | |
| context switch | 內容切換 | |
| contiguous memory allocation | 連續記憶體配置 | |
| CR3 register | CR3 暫存器 | IA-32 的 page directory 基底 |

### D–H

| English | 中文 | 補充 |
|---|---|---|
| dedicated registers | 專用暫存器 | 快但小 |
| descriptor table | 描述符表 | IA-32 segmentation |
| displacement | 位移 | |
| dynamic linking | 動態連結 | 執行時連結，用 stub |
| dynamic loading | 動態載入 | 用到才載入 |
| dynamic relocation | 動態重定位 | 執行時由 MMU 加上 base |
| dynamic storage-allocation problem | 動態儲存配置問題 | first／best／worst fit |
| effective memory-access time (EAT) | 有效記憶體存取時間 | |
| execution time | 執行時 | 又稱 run time |
| executable file | 執行檔 | |
| external fragmentation | 外部碎片 | |
| first-fit | 最先適配 | 第一個夠大的 hole |
| fragmentation | 碎片 | |
| frame | 頁框 | 實體記憶體的固定大小 block |
| frame table | 頁框表 | 整個系統一份 |
| free-frame list | 空頁框串列 | |
| hash table | 雜湊表 | |
| hashed page table | 雜湊分頁表 | |
| hierarchical paging | 階層式分頁 | |
| hit ratio | 命中率 | α |
| hole | 空洞 | 一塊可用記憶體 |

### I–O

| English | 中文 | 補充 |
|---|---|---|
| inner page table | 內層分頁表 | |
| input queue | 輸入佇列 | 等著載入的 process |
| internal fragmentation | 內部碎片 | |
| interrupt vector | 中斷向量 | 放在 low memory |
| inverted page table | 反轉分頁表 | 每個 frame 一個 entry |
| limit register | 界限暫存器 | 合法範圍大小 |
| linear address | 線性位址 | IA-32 segmentation 的輸出 |
| linkage editor | 連結編輯器 | linker |
| linker | 連結器 | |
| load time | 載入時 | |
| loader | 載入器 | |
| logical address | 邏輯位址 | CPU 產生 |
| logical address space | 邏輯位址空間 | |
| memory image | 記憶體映像 | |
| memory protection | 記憶體保護 | |
| memory-management unit (MMU) | 記憶體管理單元 | 硬體 |
| memory-protection violation | 記憶體保護違規 | |
| multiple-partition allocation | 多重分割配置 | |
| object file | 目的檔 | |
| offset | 偏移 | |
| outer page table | 外層分頁表 | |

### P–R

| English | 中文 | 補充 |
|---|---|---|
| page | 頁 | 邏輯記憶體的固定大小 block |
| page address extension (PAE) | 實體位址延伸 | IA-32，36-bit、64 GB |
| page directory | 頁目錄 | IA-32 外層表 |
| page directory pointer table | 頁目錄指標表 | PAE 最上層 |
| page in | 頁面換入 | |
| page number (p) | 頁號 | |
| page offset (d) | 頁內偏移 | |
| page out | 頁面換出 | |
| page size | 分頁大小 | 2 的次方 |
| page table | 分頁表 | 每個 process 一份 |
| page-table base register (PTBR) | 分頁表基底暫存器 | |
| page-table length register (PTLR) | 分頁表長度暫存器 | |
| paging | 分頁 | |
| parallel search | 平行搜尋 | TLB |
| partition | 分割區 | |
| physical address | 實體位址 | 記憶體單元看到的 |
| physical address space | 實體位址空間 | |
| privileged instruction | 特權指令 | |
| protection bits | 保護位元 | R/W、RO、X |
| pure code | 純碼 | 同 reentrant code |
| reentrant code | 可重入碼 | 不會修改自己 |
| region | 區域 | ARMv8 的大區塊 |
| relocatable address | 可重定位位址 | |
| relocatable code | 可重定位碼 | |
| relocation | 重新定址、重定位 | |
| relocation register | 重定位暫存器 | 即 base register |
| replacement policy | 替換策略 | TLB |
| resident | 常駐的 | resident OS |

### S–Z

| English | 中文 | 補充 |
|---|---|---|
| segment | 段 | |
| segment descriptor | 段描述符 | |
| segmentation | 分段 | |
| selector | 選擇器 | IA-32，16 bits |
| shared library | 共享函式庫 | |
| shared pages | 共享頁 | |
| span | 跨度 | Solaris hash entry 涵蓋的 page 數 |
| static linking | 靜態連結 | |
| stub | 小樁 | 動態連結用的小段程式 |
| swap in | 換入 | |
| swap out | 換出 | |
| swapping | 置換 | |
| swapping with paging | 以頁為單位的置換 | |
| symbolic address | 符號位址 | 例：count |
| transfer time | 傳輸時間 | swap 的主要成本 |
| translation look-aside buffer (TLB) | 轉譯後備緩衝區 | |
| translation storage buffer (TSB) | 轉譯儲存緩衝區 | Solaris |
| translation table entry (TTE) | 轉譯表項目 | Solaris |
| trap | 陷阱 | |
| TTBR | 轉譯表基底暫存器 | ARM |
| valid-invalid bit | 有效-無效位元 | |
| variable partition | 可變分割區 | |
| virtual address | 虛擬位址 | 同 logical address |
| wired down | 固定 | 不被替換的 TLB entry |
| worst-fit | 最差適配 | 最大的 hole |
| x86-64 | x86-64 架構 | 48-bit 定址、四層 |
