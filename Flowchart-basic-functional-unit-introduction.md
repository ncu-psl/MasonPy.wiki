***
# 基本功能塊有以下五大類Start、End、Process、Decision、Loop
***
## Start、End
>ExtremePoint(Start、End)功能塊，流程圖之中扮演的角色為藉由索引流程的起始，和終點的結束，輔助MasonPy有個正確的執行開始與結束。
***
## Process功能塊
>Process功能塊事先預想領域專家可能會做的設置行為，預先設置做基本可能的功能method以便領域專家設計其領域的DSL，並有適當的限制格式，因為程式運行Decision與Loop會從中讀取變數名稱與其值，作為判斷式，判斷、變更下一步驟，也確保User若修改輸入參數時能正確索引到變數並更改，設計者依照格式後可以正確的執行程式。當中設定有變數設定區，公式設定區提供專家建立變數及公式；變數更動區則是能讓MasonPy使用者能夠適度的修改或輸入參數值做變更；也提供功能塊說明區，讓創建好的功能塊有輔助說明，使得programming experts能夠將功能塊的運算公式或使用方式說明傳達給End User。
***
## Decision功能塊
>Decision功能塊內部建構可以索引變數功能，將變數提供給End User選擇，以便操作且避免End User使用不存在的變數造成程式因無該變數而錯誤，Decision能夠讓使用者能簡便的選擇變數、選取比較符號(>、<、=、≦、≧)、輸入比較數值，達到設定條件式，如此一來，不必像一般在撰寫程式時，需了解程式碼後，到指定的程式碼部份安插進條件式，Decision讓使用者設定兩條輸出線，一條往符合條件式，一條往不符合條件式方向，Decision功能塊內部會依據條件式正確錯誤，回傳當前流程輸入的資料去判別代入Decision中條件式的結果，它是需要往輸出線中的正確線方向或錯誤線方向運行，然後依據輸出線連結前往，執行下一個功能塊動作。
***
## Loop功能塊
>Loop功能塊提供循環的功能，在程式設計中循環式常見的手法，附帶有兩種設定循環的方式，計數器及終止條件方式，可選擇其一方式設定或兩種方式同時使用，條件達到其一則會終止循環。計數器可以直接指定循環次數，終止條件方面同於Decision的方式設定終止條件一旦達到，就結束循環，Loop功能近似於能做到while迴圈設定循環次數，內部並寫有判斷條件，達到就break出迴圈。  

# Basic functional units: Start, End, Process, Decision, Loop

## Start, End
>ExtremePoint(Start、End) units plays the role as the start/end of the flow diagram.
## Process
>Process unit is the predefined method which engineers would probably use in their program. But there is a restricted format, for the program will read the variable names and values as a reference for what should do next while running the Decision and Loop units, this ensures that user's input and modification can be executed correctly after following the format. There are some variable setting areas:
>- Formula setting area provides engineers to create variables and formulas. 
>- Variable modification area allows users to enter or modify parameter. 
>- Function block description area which enables engineers to add the formula description for the functional unit to the End-User.
## Decision
>Decision can index the variable and provide the options to the End-Users, in order to avoid them using a non-existent variable which may lead to the program fail. 
>Decision allows the user to select the variable, for example, comparison symbols (>, <, =, ≦, ≧), and then enter the parameters. In this way, there's no need for users to understand how to write a program, simply insert the decision block to control the process of the the flow diagram. It allows users to set two possible output, one for conditional true the other for false. According to the conditional expression and the parameters, decision unit will determine which way to go and perform the next execution.
## Loop
>The Loop provides the function of looping. In the programming design, loop is a common mechanism. There are two ways to create the loop, 
>1. the counter 
>It can explicitly indicate how many times we want to loop.
>
>2. the terminate condition 
>The termination condition works as the same as Decision.
>
>You can use one or both technique at the same time. The Loop function is similar to the while loop, once it meets the termination condition, the loop ends. 