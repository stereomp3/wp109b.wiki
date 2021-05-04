JavaScript 的字串
簡介
javascript 語言中的字串，基本上您可以想像為一個《字元陣列》，但必須注意的是，字串和陣列還是有少許不同的，例如字串裏就沒有 push 這個函數，但是卻有 substr 這樣的字串函數。

接著、還是讓我們用交談的方式，先練習一下字串的操作方式！

字串操作
$ node<br>
> x = "hello"<br>
'hello'<br>
> x.length<br>
5<br>
> x[3]<br>
'l'<br>
> x[2]<br>
'l'<br>
> x[1]<br>
'e'<br>
> x[0]<br>
'h'<br>
> x[5]<br>
undefined<br>
> x[4]<br>
'o'<br>
> x=x+" world" // 字串可以用 + 號進行連接 (請注意 + 號對字串和數值有不同的意義，如果您將 "3"+"4" 會得到 "34"，而不是 7)。<br>
'hello world'<br>
> x<br>
'hello world'<br>
>
字串函數<br>
javascript 的字串有兩個函數可以用來取出子字串，一個是 substr, 另一個是 substring, 這兩個函數的第二個參數意義不同，其函數規格如下所示：<br>

str.substr(start[, length]) : 第二個參數是長度<br>
str.substring(indexStart[, indexEnd]) : 第二個參數是結尾的位置<br>
字串操作：<br>

> x = "0123456789"<br>
'0123456789'<br>
> x.substr(3,2) // 從第 3 個開始取出長度為 2 的子字串。<br>
'34'<br>
> x.substr(4,5) // 從第 4 個開始取出長度為 5 的子字串。<br>
'45678'<br>
> x.substring(3,7) // 取出從第 3 個開始到第 7 個之前的子字串。(不包含第 7 個)<br>
'3456'<br>
> x.substring(3,9)) // 取出從第 3 個開始到第 9 個之前的子字串。(不包含第 9 個)<br>
'345678'<br>
> x.length  // 取出字串 x 的長度<br>
10<br>
> s = "abCDEfg" // 設定 s 字串<br>
'abCDEfg'<br>
> s.toUpperCase() // 把 s 轉大寫後傳回<br>
'ABCDEFG'<br>
> s.toLowerCase() // 把 s 轉小寫後傳回<br>
'abcdefg'<br>
> y = "     abc      " // y 是一個有前後空白的字串<br>
'     abc      '<br>
> y.trim() // trim() 會把前後的空白去掉<br>
'abc'<br>
> s            // 雖然做了轉大小寫的動作，但是不會改變 s 的值。<br>
'abCDEfg'<br>
> s.concat(y) // 將 s 和 y 進行連接<br>
'abCDEfg     abc      '<br>
> s.charAt(5) // 取出第 5 個字元<br>
'f'<br>
> s.charCodeAt(5) // 取出第 5 個字元的 unicode 代碼<br>
102<br>
> s.charCodeAt(0) // 取出第 0 個字元的 unicode 代碼<br>
97<br>
> s.charAt(0) // 取出第 0 個字元<br>
'a'<br>
> s.slice(3) // 切出第 3 個之後的內容<br>
'DEfg'<br>
[JavaScript 的字串](http://programmermedia.org/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/JavaScript/%E5%9F%BA%E7%A4%8E/string.md)