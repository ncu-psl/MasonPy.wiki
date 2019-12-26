***
## MasonPy DSL指令

MasonPy的DSL指令格式是由List表達，一個功能塊的List格式為[功能塊名稱+編號，匯入的模組，輸入線list，輸出線List，其他附加條件]，由List可得知其為哪種功能塊、用哪種模組、有哪些輸入線、哪些輸出線。

| 格式 | --- | --- | --- | --- |
|    :---     |     :---      |     :---      |     :---      |     :---      |
| BlockName+RandomNum | ModuleName | 輸入線名稱list | 輸出線名稱list | 其他附加條件 |
|    ---     |     ---      |     ---      |     ---      |     ---      |
| 'Start+ RandomNum' | 'ExtremePoint'(內建名稱) |    [ ]    | [ '輸出線名稱' ] |      ---      |
| 'End+ RandomNum' | 'ExtremePoint'(內建名稱) | [ '輸入線名稱' ] | [ ] |      ---      |
| 'Mode+ RandomNum' | 'DefinedModuleName'(自建名稱) | [ '輸入線名稱' ] | [ '輸出線名稱' ] | [ [欲修改的變數1,值], [欲修改的變數2,值],…[] ] |
| 'Decision+ RandomNum' | 'Decide'(內建名稱) | [ '輸入線名稱' ] | [ True輸出線名稱, False輸出線名稱 ] |      [‘比較參數’, ‘operator’, ‘數值’] |
| 'Loop+ RandomNum' | 'Loop'(內建名稱) | [ '輸入線名稱' ] | [ End輸出線名稱, continue輸出線名稱 ] |      [‘比較參數’, ‘operator’, ‘數值’], Counter次數 |
| 'Loop+ RandomNum+break' | 'Loop'(內建名稱) | [ '輸入線名稱' ] | [ '輸出線名稱' ] |      ---      |
***


## 流程list格式

以此種設置方式若對List中的個功能塊List之間任意調換順序仍可正確，只要連結線無誤，程式會依據起使功能塊Start開始索引，依照連結線名稱索引跳至下一指定功能塊執行動作，直至到功能塊End結束流程程式。

list =[

[Block_A],

[Block_B],

[Block_C],

.

.

.

]

***
## example

list=[

[ 'Start0', 'ExtremePointMode', [ ], [ 'line_0' ] ],

[ 'Mode0', 'testMode_A', [ 'line_0' ], [ 'line_1' ] ],

[ 'Decision0', 'Decide', [ 'line_1' ], [ 'line_2', 'line_6'], ,[ 'X', 100, '>' ] ]

[ 'Mode1', 'testMode_B', [ 'line_2', 'line_5' ], [ 'line_3' ] ],

[ 'Loop0', 'Loop', [ 'line_3' ], [ 'line_4', 'line_5' ],[ None, None, None ], 5 ],

[ 'Mode2', 'testMode_C', [ 'line_6', 'line_9' ], [ 'line_7' ] ],

[ 'Loop0', 'Loop', [ 'line_7' ], [ 'line_8', 'line_9' ], [ 'X', 0, '=' ], 5 ],

[ 'End0', 'ExtremePointMode', [ 'line_4', 'line_8' ], [ ] ],

]

![FCEX](https://user-images.githubusercontent.com/32979665/58601369-0c65bc80-82bb-11e9-9cf0-d740d9554602.JPG)
***
# MasonPy DSL
***
## MasonPy DSL instruction

DSL instruction format of MasonPy is expressed by List. The list format of a functional unit is [functional unit name + number, imported module, input line list, output line list, other additional conditions]. We can know the detail information from list.

| Format                  | ---                                  | ---                  | ---                                             | ---                                                                          |
|:----------------------- |:------------------------------------ |:-------------------- |:----------------------------------------------- |:---------------------------------------------------------------------------- |
| BlockName+RandomNum     | ModuleName                           | InputLineName list   | OnputLineName list                              | Other additional conditions                                                  |
| ---                     | ---                                  | ---                  | ---                                             | ---                                                                          |
| 'Start+ RandomNum'      | 'ExtremePoint'(Built-in name)        | [ ]                  | [ 'OntputLineName' ]                            | ---                                                                          |
| 'End+ RandomNum'        | 'ExtremePoint'(Built-in name)        | [ 'InputLineName' ]  | [ ]                                             | ---                                                                          |
| 'Mode+ RandomNum'       | 'DefinedModuleName'(customize name) | [ 'InputLineName' ] | [ 'OntputLineName' ]                            | [ [Variable 1 to be modified,value], [Variable 2 to be modified,value],…[] ] |
| 'Decision+ RandomNum'   | 'Decide'(Built-in name)              | [ 'InputLineName' ]  | [ True OntputLineName, False OntputLineName ]   | [‘Compare parameter’, ‘operator’, ‘value’]                                   |
| 'Loop+ RandomNum'       | 'Loop'(Built-in name)                | [ End OntputLineName, continue OntputLineName ] | [ 'InputLineName' ]  | [‘Compare parameter’, ‘operator’, ‘value’], Counter times                    |
| 'Loop+ RandomNum+break' | 'Loop'(Built-in name)                | [ 'OntputLineName' ]                            | [ 'InputLineName' ]  | ---                                                                          |
***


## List flow format

In this way, the order of the functional units in the list can be arbitrarily changed, as long as the connection line is correct. The program will start indexing according to the Start of the functional unit and jump to the next specified functional unit according to the index of the connect line name. It will execute until the End of the functional unit.


list =[

[Block_A],

[Block_B],

[Block_C],

.

.

.

]

***
## example

list=[

[ 'Start0', 'ExtremePointMode', [ ], [ 'line_0' ] ],

[ 'Mode0', 'testMode_A', [ 'line_0' ], [ 'line_1' ] ],

[ 'Decision0', 'Decide', [ 'line_1' ], [ 'line_2', 'line_6'], ,[ 'X', 100, '>' ] ]

[ 'Mode1', 'testMode_B', [ 'line_2', 'line_5' ], [ 'line_3' ] ],

[ 'Loop0', 'Loop', [ 'line_3' ], [ 'line_4', 'line_5' ],[ None, None, None ], 5 ],

[ 'Mode2', 'testMode_C', [ 'line_6', 'line_9' ], [ 'line_7' ] ],

[ 'Loop0', 'Loop', [ 'line_7' ], [ 'line_8', 'line_9' ], [ 'X', 0, '=' ], 5 ],

[ 'End0', 'ExtremePointMode', [ 'line_4', 'line_8' ], [ ] ],

]

![FCEX](https://user-images.githubusercontent.com/32979665/58601369-0c65bc80-82bb-11e9-9cf0-d740d9554602.JPG)
