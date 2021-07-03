# [HOME](https://github.com/stereomp3/wp109b/wiki) <br>
<hr>
書籤: <a href="https://github.com/stereomp3/wp109b/wiki/week12.md#javascript-html-dom---changing-html">改變圖片,</a> 
<a href="https://github.com/stereomp3/wp109b/wiki/week12.md#javascript-html-dom-elements">querySelector,</a> 
<a href="https://github.com/stereomp3/wp109b/wiki/week12.md#javascript-timing-eventsimportant">Clock,</a>
<a href="https://github.com/stereomp3/wp109b/wiki/week12.md#javascript-html-dom-eventlistener">新增事件,</a>
<a href="https://github.com/stereomp3/wp109b/wiki/week2.md#5formatting%E6%A0%BC%E5%BC%8F%E5%8C%96">對文字進行修改,</a>
<a href="https://github.com/stereomp3/wp109b/wiki/week12.md#javascript-html-dom-navigation">節點和樹狀關係,</a>
<a href="https://github.com/stereomp3/wp109b/wiki/QA.md#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E9%81%94%E5%BC%8F%E8%A9%B3%E6%83%85">正規表達式,</a>

<br> **alt+shift+f**可以自動縮排
<hr>

[CSS寫在外部程式，利用下面的程式](https://www.w3schools.com/css/css_howto.asp)

```
<head>
  <link rel="stylesheet" href="???.css">
</head>
```

<br>

[JavaScript寫在外部程式，利用下面的程式](https://www.w3schools.com/js/js_whereto.asp)

```
<script src="???.js"></script> //src是引用外部資源
```

<br>

[display寫法](https://www.w3schools.com/css/css_display_visibility.asp)

```
h {
  display: inline;    //一個接一個不換行
  display: block;     //可以看見(有實體)
  display: none;      //不可以看見('沒'有實體)
  visibility: hidden; //不可以看見(有實體)
  visibility: visibe; //可以看見(有實體)
}
```

<br>

[易忘tag]

```
<ul>代表unorder list (分行)</ul>
<ol>代表order list (1.2.3….)</ol>
<li>代表list item (點點)</li>

<table>
<tr>代表列</tr>
<th>代表列裡面的一行，就是一格，粗體字，向中對齊</th>
<td>代表列裡面的一行，就是一格，一般字，向左對齊</td>
使用表格功能要用table包起來
</table>
```

<br>

[易忘功能]

[CSS button](https://www.w3schools.com/css/css3_buttons.asp)
```
z-index: 2;    //可以表示圖層，預設0吧

text-align(水平對齊)
text-align: left;    //這靠左對齊
text-align: center;  //置中對齊
text-align: right;   //靠右對齊

text-Baseline(垂直對齊)
text-Baseline: op;        //基準線在文字的上邊
text-Baseline: middle;    //基準線在文字的中間
text-Baseline: bottom;    //基準線在文字的下邊
text-Baseline: hanging;   //懸掛基線
text-Baseline: alphabetic;//字母基線
```

<br>

[重要功能]
```
.grid-container > div{
     //把class全放到div裡面
}

@media only screen and (max-width: 600px){
    //視窗改變到width: 600px發生函式裡的變化
}

tr:nth-child(even){
    //套用到tr[單數]
}
tr:nth-child(odd){
    //套用到tr[雙數]
}

.column div h2{
    //套用到class="column"的div裡面的h2
}
```
<br>

重要圖片
<img src= "https://raw.githubusercontent.com/stereomp3/wp109b/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%B8%8A%E8%AA%B2/19.png" alt= "error">