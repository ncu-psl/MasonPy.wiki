![](https://i.imgur.com/A2RtIEQ.png)

##  工具列 Toolbar
### File
File中有Import跟Export，Import可以從與GUI.py同個路徑的flow_chart.txt中取得DSL的資料，把它轉成圖形化的流程圖顯示在繪製區；Export可以將繪製區中的流程圖轉成DSL，並把資料存在flow_chart.txt。

There are Import and Export.
- Import : Get the DSL data from flow_chart.txt in the same path as GUI.py
- Export : The flow chart in drawing panel can be converted to DSL, and the related data will be record in flow_chart.txt.

### Run
Run可以開始執行繪製區中的流程圖，若成功執行完會將最後一個執行的Process的所有參數顯示在資訊區的上方。

To execute the flow chart on drawing panel. 
If the execution is completed successfully, all parameters of the last executed Process will be displayed at the top of the information area.
### intro
intro會顯示簡單的界面介紹。
  
intro will show a simple interface introduction.
## 功能區 Function area
### 圓形 Circle
圓形可以在繪製區建立Start或End的物件。  

Create the Start unit or End unit on the drawing panel.
### 長方形 Rectangle
可以建立使用者所自訂的Process。  

Create the user defined Process.
### 菱形 Diamond
可以建立Decision物件。  

Create the Decision unit.
### 六邊形 Hexagon
可以建立Loop物件。  

Create the Loop unit.
### 紅線/綠線 Red line / Green line
點擊會進入拉線模式，在這模式下繪製區的物件都無法被拖動，可以透過點擊2個物件來作為線的起始點跟終點畫出True line或False line。在拉線模式下點擊另一種線可以切換想畫的線；點擊目前所選的線種會離開拉線模式。

Click to enter line drawing mode, any units on the drawing panel can not be moved at this moment. User can select two units as start piont and end point of the line. Click on another line type button to switch the line type, or click on the currently selected line type button to leave the line drawing mode. 

## 繪製區 Drawing panel
繪製流程圖的主要區塊，裡面的物件可透過按著右鍵來拖曳，單擊左鍵可以設定參數或看目前參數值。

It is the major area to draw the flow diagram.
The units can be dragged by pressing the right button, or clicking left button can be used to set parameters or view the parameter values at present.

## 資訊區 Information area
上方會顯示執行完流程圖的結果，下方會在Debugger發現錯誤時顯示它所產生的訊息。

The execution results will be displayed at the top of the information area, and the error message from Debugger will be at the bottom.

