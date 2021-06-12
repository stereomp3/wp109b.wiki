# [HOME](https://github.com/stereomp3/wp109b/wiki) <br>
download docx note  [網頁設計第十四次上課.docx](https://github.com/stereomp3/wp109b/tree/main/week16)
<hr><hr>

# CSS Responsive
## RWD(Responsive web desinged) intro <br>
這個是響應式的網站設計，根據不同裝置做出不同顯示方式 <br>
主要是用下面的方式:

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
@media only screen and (max-width: 600px) {
  /* For tablets: */
//響應式的變化寫在裡面
}
@media only screen and (max-width: 768px) {
  /* For desktop: */
//響應式的變化寫在裡面
}
```
前面的@media是專門給手機，平板，有螢幕用的。 <br>
也有@printer不過很少用
## RWD Viewport

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/01.png" alt="error"> <br>

```
width=device-widh //代表this的寬度變成裝置寬度
initial-scale=1.0  //代表初始設定為100%
```

## RWD Grid(網格) View <br>

把網頁用網格分開，好做排版
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/02.png" alt="error"> <br>

## RWD Imges <br>

利用下面的控制選項，可以讓圖片(或選項)自動調整大小

```
img {
  width: 100%;
  height: auto;
}
```

再配合前面的@media，就可以讓網頁觀賞性大提升

## RWD Videos <br>
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/03.png" alt="error"> <br>

Video標籤:

```
<video width="320" height="240" controls> //可改成autoplay或muted
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.ogg" type="video/ogg">
  Your browser does not support the video tag. //不支援時顯示
</video>
```

Audio標籤

```
<audio controls> //可改成autoplay或muted
  <source src="horse.ogg" type="audio/ogg">
  <source src="horse.mp3" type="audio/mpeg">
Your browser does not support the audio element. //不支援時顯示
</audio>
```

## RWD Frameworks, Templates <br>

這兩個基本上算是在介紹套件，網路上的RWD通常都設計得還不錯，但要用需要標明出處喔!!

<hr>

# CSS Grid

## Grid intro <br>

Grid layout是比較新的寫法，通常搭配div來做使用

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/04.png" alt="error"> <br>

可以設置其他元素改變樣式

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/05.png" alt="error"> <br>

設置inline-grid不會填滿螢幕，會固定大小

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/06.png" alt="error"> <br>
 
## Grid Container <br>

可以設置容器物件間格

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/07.png" alt="error"> <br>
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/08.png" alt="error"> <br>
 
也可以讓每個間格都一樣

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/09.png" alt="error"> <br>
 

```
justify-content: start;        //全部靠左
justify-content: end;         //全部靠右
align-content: center;        //全部靠中
align-content: start;         //全部靠上
align-content: end;          //全部靠下
align-content: space-evenly;   //平均分配
align-content: space-around;  //上下正常，中間空很大
```


## Grid Item <br>

可以指定物體位置
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/10.png" alt="error"> <br>

這邊也可以用

```
grid-column: 1 / 3;     //從1到2
grid-column: 1 / span 2  //從1開始，在後兩格

grid-row: 2/ 4;         //從2到3
grid-column: 2 / span 2  //從2開始，在後兩格
```

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/11.png" alt="error"> <br>

下面的例子是把收到這個class的區域取名子，再帶入到grid裡
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/12.png" alt="error"> <br>

.和.中間要有空格!

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/13.png" alt="error"> <br>
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/14.png" alt="error"> <br>
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/15.png" alt="error"> <br>
 
指定位置上大小

<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/16.png" alt="error"> <br>
 

<hr> 

# CSS SASS <br>

如果要寫大網站，或是很複雜的CSS，可以用這個套件，比較好維護，可以宣告變數。 <br>
這個必須要經過編譯，才可以轉成CSS。 <br>

[SASS編譯]( https://sass-lang.com/install)

可以在VScode裡面打下面的指令行安裝:

```
npm install -g sass       //用node.js安裝
choco install sass        //用choco安裝
brew install sass/sass/sass //make電腦安裝
```

如果安裝好了，要編譯就打以下指令

```
sass source/stylesheets/index.scss build/stylesheets/index.css
```

可以寫.sass版本的code和.scss的code。 <br>

sass不寫{}或;之類的符號，而scss需要，感覺scss可讀性較高


<hr>

# APP

## sci
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/17.png" alt="error"> <br>

數學式運算，引用外部資源
 
<img src="https://github.com/stereomp3/wp109b/blob/main/homework/picture/%E7%B6%B2%E9%A0%81%E8%A8%AD%E8%A8%88%E7%AC%AC%E5%8D%81%E5%9B%9B%E6%AC%A1%E4%B8%8A%E8%AA%B2/18.png" alt="error"> <br>

Init()其實我不太了QQ，不過好像沒他就沒法執行

## pos-report

如果要使用localStorage，這個是很好的參考! <br>
這部分..恩，我只能說這部份程式碼很大，我稍微整理:

```
const Report = {};
const Pos = { order: { totalPrice: 0, records: [], submitted: false } };
const Lib = {};
const Setting = {};
const Shop = { name: '茶舖子', address: '金門縣金寧鄉安美村湖南 33 號', tel: '082-333333', items: {'紅茶': 20, '綠茶': 20, '珍珠奶茶': 35 }, addons: {'去冰': 0, '半糖': 0, '熱': 0, '加鮮奶': 10 }, orderCount: 0, };
const Ui = {};
//先把每個資料夾的主要東西列出來，這些都是大物件，用pos讓我們選單，再把單送到shop矩陣的物件裡面，再用localStorge去存(沒伺服端的替代方法)，report是把shop的東西放到裡面讓我們可以看到，setting把shop的物件列出，再使我們可以修改，甚至增加裡面的內容，lib式顯示時間(定單)，ui是版面的變動控制。
```

這是一個很有系統化的程式，可以看看他的[原始碼]( https://gitlab.com/ccc109/wp/-/tree/master/11-app/pos2/pos6)
