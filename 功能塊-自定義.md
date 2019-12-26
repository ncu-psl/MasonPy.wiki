***
>MasonPy現行以流程圖方式的設計實作有基本功能塊Start、End、Process、Decision、Loop，它在基本的流程運行中所需要的功能與使用上所需的條件要素，也已內建建構完成，提供直接的使用。

>剩下僅需領域程式設計專家給予它靈魂——自定義的功能塊，在這項可自定義的功能塊設計的目的是專門提供領域程式設計專家，將其領域所需要的資料處理、科學運算、演算法設計……等等的可能需要的功能或是需要重複性使用的動作，加以設計包成功能塊來提供End User快速使用。

>MasonPy implements the basic function with its functional units, Start, End, Process, Decision, and Loop with flow diagram. While the remaining part is given by the engineers to create their user defined function unit, which may include like data processing, scientific operations, and algorithm for the specific domain, or other frequently-used calculations, encapsulated as functional units to provide End-User with a quick way to build the program.
***
## UML of functional unit
OOP方式繼承Process後，將自行撰寫所屬領域的DSL，變數與值、公式或演算法、功能塊敘述說明……等依序放入Process以建構好的指定method中，使得各method所提供的功能塊正確發揮。

After inheriting Process according to OOP, add own DSL, variables, values, formulas, algorithms, functional unit descriptions, etc. to the process in order to the specified method, so that the functional units provided by each method can work correctly.

![blocks_UML](https://user-images.githubusercontent.com/32979665/58606073-a97d2100-82cc-11e9-9c5b-77a6840eadc6.png)
***
## Method description
### 自定義功能塊 基本設置功能如下 The basic setup functions of user define functional unit are as follows:
* 參數初始化 Parameter initialization
* 參數修改 Parameter modification
* 公式設定 Formula setting
* 執行功能塊動作 Perform functional unit actions
* 功能塊文字敘述設定 Functional unit description setting
* 檢查連結線是否有連結至目標物 Check if the connect line is connected to the target
* 檢查是否已有連結線 Check if there is a connect line
* 提取自身或其他功能塊內部變數與值 Extract internal variables and values of itself or other function units

![example code](https://user-images.githubusercontent.com/32979665/58606011-7470ce80-82cc-11e9-84e8-4c190375d075.jpg)

***
## 自定義功能塊範例 Example of user defined functional unit
![海龍範例code](https://user-images.githubusercontent.com/32979665/58608258-522f7e80-82d5-11e9-87c4-190f1d0fc910.png)

***
## 匯入自定義功能塊 Import user defined functional unit
於SetModule.py檔案中getClass的method設定欲匯入之功能塊Class名稱，SetModule.py檔案會抓取整個Project中.py檔的路徑，再經由比對欲匯入的領域專家所設定DSL(功能塊)的class名稱後，將功能塊匯入以提供 End User 使用。

We can import the user difined units by setting the class name from the getClass method in the SetModule.py file, then it will fetch the datapath of every .py file in the project, and compare with the DSL class name we indicate to import the module in the program and provide it for End-users.
### 匯入範例 Import Example
![importEg](https://user-images.githubusercontent.com/32979665/58612280-91190080-82e4-11e9-8b52-2ccfbd2c535f.JPG)
