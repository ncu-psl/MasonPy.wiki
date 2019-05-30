***
## Debugger UML Diagram
![Debugger UML](https://user-images.githubusercontent.com/32979665/58602807-ce6b9700-82c0-11e9-8075-23b2d41b2a06.JPG)
***
## Debugger 錯誤訊息
***
## 端點 錯誤訊息
| 端點 錯誤訊息 | --- | --- |
|    :---     |     :---      |     :---      |
| Error: 端點錯誤  | 數量不足 | 數量過多 |
|  檢查端點Start數量  | `缺少 Start` | `Start 僅能有一個` |
|  檢查端點End數量 | `缺少 End` |      ---      |
***
## 連接線 錯誤訊息
| 連接線 錯誤訊息 | --- | --- | --- | --- |
|    :---     |     :---      |     :---      |     :---      |     :---      |
| Error:  連接線錯誤`  | 輸入線數量不足 | 輸入線數量過多 | 輸出線數量不足 | 輸出線數量過多 |
|  檢查Start連接線數量  | `Start 不得有輸入線` | `Start 不得有輸入線` | `Start 缺少輸出線` | `Start 僅能一條輸出線` |
| 檢查End連接線數量 | `End 缺少輸入線` |      ---      |      ---      | `End 不得有輸出線` |
| 檢查Process連接線數量 | `Process 缺少輸入線` |      ---      | `Process 缺少輸出線` | `Process 僅能一條輸出線` |
| 檢查Decision連接線數量 | `Decision 缺少輸入線` |      ---      | `Decision 輸出線必須為兩條,目前不足?條` | `Decision 輸出線僅能兩條,目前過多` |
| 檢查Loop連接線數量 | `Loop 缺少輸入線` |      ---      | `Loop 輸出線必須為兩條,目前不足?條` | `Loop 輸出線僅能兩條,目前過多` |
***
## Decision 參數設定錯誤
| Decision 參數設定錯誤 | --- |
|    :---     |     :---      |
| 檢查Decision條件式  | `條件式  比較值錯誤` |
***
## Loop 參數設定錯誤
| Loop 參數設定錯誤 | --- |
|    :---     |     :---      |
| 檢查Loop終止條件式  | `條件式  比較值錯誤` |
| 檢查Loop的Counter  | `Counter 錯誤` |
| 檢查Loop是否有條件式或 Counter  | `至少須設定 條件式 或 Counter` |

