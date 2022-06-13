# CSS的特點
* 精確定位、控制文字、圖片

## CSS選擇器
**元素選擇器**

分爲`<p>,<ul>,<li>`進行CSS的選取

         <style>
         p{
           color : red ;
         font-size:20 px;
          }
         ul{
         list-style-type : none;
         }
        </style>

**屬性選擇器**
根據需要的屬性個屬性值來選擇元素

* 把需要的屬性寫在`{}`中，包含標題`（title）`的所有元素

`* [title]{color : red ;}`

### 盒子模型
* Margin（外邊距）：清除邊框區域，透明且沒顔色
* Border (邊框)：邊框周圍的填充和内容。邊框會受盒子的背景顔色影響
* Padding (内邊距):清除内容周圍的區域，受框中填充的背景顔色影響
* Content (内容):顯示内容，文本，圖像

### 設置外邊距
* margin:設置所有的外邊距屬性
* margin-top:設置元素的上邊距
* margin-right:設置元素的右邊距
* margin-bottom:設置元素的下邊距
* margin-left:置元素的左邊距

### 字體樣式
* font-family:設置字體
* font-size:設置字體大小

`font-size:20px;`

**邊框樣式**
**border-color邊框顔色**

`border-color: red ;`



