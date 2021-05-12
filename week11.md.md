# [HOME](https://github.com/stereomp3/wp109b/wiki) <br>
download docx note [網頁設計第九次上課.docx](https://github.com/stereomp3/wp109b/tree/main/week11)

<hr/><hr/>

# 期末作業講解＋應用展示

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/01.png" alt= "error"> <br>

前幾周講到03-js
這禮拜先快速帶過
下周後再詳細講解功能

```
04-dom, 05-bom 是在講一些基本的功能，可以參考 
06-module 是比較先進的語法，先不討論
07-storage 可以把一些東西暫存在網頁上
08-canvas 這個裡面講的功能很有趣(繪圖功能)，如果要做遊戲可以先看，裡面有些東西要開伺服器
11-app 裡面有可以讓人貼文的寫法，但因為沒有伺服器，所以只能貼在區域，貼文F5就會消失，作網站很多東西都是從留言板開始。這裡面有很多功能可以慢慢看
```

```
一個前端網站最多只能存5MB，而且存只能在單台電腦
套版和參考樣式必須要把來源貼上，並說明
```

<hr/>

##　04-dom
* CACULATOR

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/02.png" alt= "error"> <br>

```
盡量不要用eval，因為會有資訊安全的問題。駭客可以傳盜取的程式進去eval，直接算出他想要的資料
這裡把計算的結果塞到result.innertext裡面。
value是代表欄位出現的值(字串)
在 ‘*’後面有selected代表預設值
```

使用

```
<meta charset='utf-8'> 
```

可以支援輸入各種文字

* 有加function的話，需要呼叫函式才會執行，不然不會執行

<hr/>

## CLOCK

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/03.png" alt= "error"> <br>

```
data是一個大Class所以要先呼叫他才能用裡面的函式
```

<hr/>

## COUNTDOWN

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/04.png" alt= "error"> <br>
 
```
prompt可以跳出小視窗讓使用者可以輸入簡單的字串
```

<hr/>

EDIABLE
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/05.png" alt= "error"> <br>

```
prompt可以跳出小視窗讓使用者可以輸入簡單的字串
```

<hr/>

GETINNER

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/06.png" alt= "error"> <br>
 
```
innerHTML用在程式碼比較多
```

<hr/>

## JSSTYLE
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/07.png" alt= "error"> <br>

<hr/>

## MENU

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/08.png" alt= "error"> <br>
 
```
這邊可以不用onmouseover改用hover
這個範例用JavaScript寫style可以做出CSS做不到的效果
```

<hr/>

## ONCLICK

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/09.png" alt= "error"> <br>
 
<hr/>

## SHOWHIDE

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/10.png" alt= "error"> <br>
 
```
display和visibility的差別在當display使用none時，空間會消失
但visibility使用hidden空間不消失，只有隱藏
```

<hr/>

TRANSLATOR
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E4%B9%9D%E6%AC%A1%E4%B8%8A%E8%AA%B2/11.png" alt= "error"> <br>

<hr/>

```
台積電會成功是因為他只是代工做晶圓，對客戶絕對保密。
C語言如果學得好，他可以寫虛擬機，編譯器，作業系統…，但需要硬體基礎
```
