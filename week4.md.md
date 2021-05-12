# [HOME](https://github.com/stereomp3/wp109b/wiki) <br>
download docx note [網頁設計第四次上課.docx](https://github.com/stereomp3/wp109b/tree/main/week4)
<hr/><hr/>

# CSS Combinator

## 1.	串接樣式 

```
型式 : div+空格+?
div p = (div和p中間的空格代表div以下不論幾層都可以找到，但要包在<div>和</div>中間)
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/01.png" 
 alt= "error"> <br>
 
```
div .abc  = (在div裡找class是abc的)
div #abc  = (在div裡找id是abc的) 
```

## 2.	立即子帶

```
型式 : div > ?
div > p = (一定要在下一層才會收到，如果在div和p之間多一層就不會顯示)
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/02.png" 
 alt= "error"> <br>

## 3. 親密兄弟關係(少用)

```
型式 : div + ?
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/03.png" 
 alt= "error"> <br>
 

## 4.一般兄弟關係(少用)

```
型式 : div ~ ?
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/04.png" 
 alt= "error"> <br>

<hr/>

# CSS Overflow

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/05.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/06.png" 
 alt= "error"> <br>

```
常用 : scroll , auto
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/07.png" 
 alt= "error"> <br>

```
scroll 是不管有沒有超出都會顯示卷軸，auto是有超出才顯示卷軸 
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/08.png" 
 alt= "error"> <br>
 
```
可以指定橫(x)和直(y)要執行的指令
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/09.png" 
 alt= "error"> <br>

<hr/>

# Float(浮動)
   
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/10.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/11.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/12.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/13.png" 
 alt= "error"> <br>
 
```
Clear
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/14.png" 
 alt= "error"> <br>

```
Clearfix(自創的Class)
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/15.png" 
 alt= "error"> <br>

<hr/>

# Inline-block

```
這個是CSS DISPLAY裡面的功能	
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/16.png" 
 alt= "error"> <br>

如果只有block就會如下圖顯示 : 
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/17.png" 
 alt= "error"> <br>

<hr/>

# Psedo-class(加:)
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/18.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/19.png"  
alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/20.png" 
alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/21.png" 
alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/22.png"  
alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/23.png"  
alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/24.png" 
alt= "error"> <br>

<hr/>

# Pseudo-element(加::)

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/25.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/26.png" 
 alt= "error"> <br>

<hr/>

# Opacity(透明度)
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/27.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/28.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/029.png" 
 alt= "error"> <br>

```
後面的都是利用前面教過的東西再組合而成
```

<hr/>

# Navigation bar

```
最普通的版本
Navbar
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/30.png" 
 alt= "error"> <br>
 
```
把點和邊消除
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/31.png" 
 alt= "error"> <br>

```
Vertial Navbar
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/32.png" 
 alt= "error"> <br> 

```
比較美觀的寫法
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/33.png" 
 alt= "error"> <br>
 
```
Horizontal Navbar
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/34.png" 
 alt= "error"> <br>

```
比較美觀的寫法
跟前面Vertial 的寫法差不多，就不贅述了
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/35.png" 
 alt= "error"> <br>
 
<hr/>

# Dropdowns

```
這個比較複雜一點
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/36.png" 
 alt= "error"> <br>
 
```
功能表大概都是用這個技巧做的
```

<hr/>

# Image Gallery

```
利用超連結<a> 加上img src=””之後再用style來修飾(float,border,margin….)
```

# Image Sprites(小圖片，小動畫)

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/37.png" 
 alt= "error"> <br>
 
<hr/>

# Attr Selector

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/38.png" 
 alt= "error"> <br>
 
```
_blank代表按下去會開新的視窗
_top  代表按下去會直接進網頁

[中夸號表示屬性]，可以設定屬性 = “…”時條件成立
```

<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/39.png" 
 alt= "error"> <br>

<hr/>

# Form

```
利用input和裡面的padding和border，float…製作
```

<hr/>

# Website Layout

```
這裡就是考驗排版能力了
```
<hr/>

# CSS Advanced
<hr/>

# Rounded Corners
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/40.png" 
 alt= "error"> <br>
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/41.png" 
 alt= "error"> <br>

<hr/>

# Transitions
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/42.png" 
 alt= "error"> <br>

<hr/>

## Problem:
 
<img src= "https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/43.png" 
 alt= "error"> <br>

```
alt的意思 Q:ALT是圖片不存在時會顯示的字

:after的意思(???)
```