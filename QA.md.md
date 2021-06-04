* 5/21

Q : 可以用書籤做案按鈕變換內容嗎? 
A : 可以，使用5/28教的hash

Q : 剛剛說的伺服器別人可以看到嗎? 所以可以存內容嗎?

Q : requestAnimationFrame(call back)
A : 就是遞迴函式

Q : 為甚麼要寫兩個requestAnimationFrame 
A : 第一個是先執行

function getMousePos(canvas, evt) {
        var rect = canvas.getBoundingClientRect();//方法返回元素的大小及其相對於窗口的位置
        return {
          x: evt.clientX - rect.left,
          y: evt.clientY - rect.top
        };
      }
裡面的evt到底是幹嘛的?x, y為什麼沒有變數類型?

Q : document.addEventListener("keydown",function(e){}) e是甚麼意思
A : mouse event，回乎函數

Q : pingpong裡面球的 ? 和 :是什麼意思

* 5/28
Q : removeClass和assClass是那個jQuer裡面的函式庫嗎
Q : append()//動態和一般的差在哪

Q : $代表甚麼 
A : 可以代表任何一個東西，可以是變數，可以是函式，這裡代表JQuery

* 6/04
Q : ${i}是什麼意思?(App - blog)
Q : App - blog裡面的funtion show parseInt(match[1])是把match[1]轉為整數
阿要幹嘛?，後面為甚麼還要加一個parse?
Q : 裡面的router後面的函數為甚麼不用加()?
Q : window.onhashchange的funtion裡for的那個也順便講一下
Q : section的功能和div的功能

* problem:

Q :
lang 是代表預設語言
charset="utf-8" , 沒寫的話有些瀏覽器會以為是別種編碼，例如 ISO8859-1，於是就會顯示錯誤，變成亂碼！
iframe 是網頁裡的一個嵌入視窗，可以嵌入顯示另一頁的內容。



Q : keycode好像被淘汰了，有甚麼可以取代的??
A : https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code

Q : 如何控制window.requestAnimationFrame(loop, canvas);的速度??
A : 設callback變數


Q : 為什麼有些變數類型要用const?
A : JS最常用的3種變數類型var(可以後宣告先使用), let(宣告後使用)
const(宣告後如果是數值就會固定，如果是宣告矩陣或class，可以改裡面的值，但不可以改型態)

Q : 11.app的tex裡面的var lines = texArea.value.trim().split('\n')是幹嘛的
A : trim()代表把texArea.value裡的空白去除，而split('\n')是把裡面的每個字加入矩陣，再用\n分開

Q : element.style {}是幹嘛的
A : 指的是現在選取的網頁區域style值，可以勾選看要不要啟用

Q : =>箭頭函式是什麼
A : 箭頭基本上是函式的縮寫
EX : f1 = function(n){retrun n+3} 可以用箭頭寫成 f2 = (n) = >n+3


Q : https://developer.mozilla.org/zh-TW/docs/Web/API/window/requestAnimationFrame
裡面函式的timeStep為甚麼不用宣告 callbackfution在其他語言也有嬤
A : window.requestAnimationFrame()他會把裡面的值傳回一個參數，所以會帶入timeStep

Q : ?是指什麼意思(App - blog)(canvus - pinpong)?
Q : 我的伺服器為甚麼連不到?