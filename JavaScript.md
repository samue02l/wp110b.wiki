## 數據類型
* 共5種簡單數據類型
* Undefined、 Null、 Boolean、 Number、 String

**1. Undefined類型**

語法描述： 

`var message;`

實列代碼：

`alert(message == undefined)//true`
* 在使用var聲明但沒加以進行變化時，變量的值為Undefined

**2. Null類型**
* 只有一個值，且是特殊的值

`var car=null;`

實列代碼：、

`alert( typeof car);//"object"`

* 直接檢測null值，就能知道相應的變量能否保存一個對象的引用

**3. Boolean類型**

* 只有兩個字面值，true和false

實列代碼：

`var message='Hello world'`

`var messageAsBoolean = Boolean (message);`

* 字符串message轉換一個Boolean值，而該值被保存在messageAS-Boolean變量

可對任何數據的值調用Boolwan（）函數，并且return一個值

**4. String類型**

* 由0或16位Unicode字符組成的字符序列

* 可用單引號（'）或雙引號(")來表示

語法描述：

`var str="Hello";`

`var str2="Hello";`

實列代碼：

`alert(str. length);`

**迴圈(Loop)**

常見的迴圈


`for for ([初始表達式]; [條件式]; [遞增表達式]) {陳述式}`

`while while (條件式) {陳述式}`

`do...while ``do {陳述式} while (條件式);`

**正規表達式**

* 用來匹配字串中字元組合的模式。

* 代表物件，這些模式在 RegExp 的 exec (en-US) 和 test (en-US) 方法中，以及 String 的 match 、replace、 search、 split 等方法中被運用
