# 5/21

Q : 可以用書籤做案按鈕變換內容嗎? <br>

```
A : 可以，使用5/28教的hash
```

Q : 剛剛說的伺服器別人可以看到嗎? 所以可以存內容嗎? <br>

```
A : 
```

Q : requestAnimationFrame(call back) <br>

```
A : 就是遞迴函式
```

Q : 為甚麼要寫兩個requestAnimationFrame <br>

```
A : 第一個是先執行
```

Q : document.addEventListener("keydown",function(e){}) e是甚麼意思 <br>

```
A : mouse event，callback函數
```

Q : pingpong裡面球的 ? 和 :是什麼意思 <br>

```
A : 
```

Q : 
```
function getMousePos(canvas, evt) {
        var rect = canvas.getBoundingClientRect();//方法返回元素的大小及其相對於窗口的位置
        return {
          x: evt.clientX - rect.left,
          y: evt.clientY - rect.top
        };
      }
```
裡面的evt到底是幹嘛的?x, y為什麼沒有變數類型? <br>

```
A : 
```

# 5/28
Q : $代表甚麼 <br>

```
A : 可以代表任何一個東西，可以是變數，可以是函式，這裡代表JQuery
```

Q : append()//動態和一般的差在哪 <br>

```
A : 
```

# 6/04
Q : ${i}是什麼意思?(App - blog) <br>

```
A : 
```

Q : App - blog裡面的funtion show parseInt(match[1])是把match[1]轉為整數，功能式甚麼?，後面為甚麼還要加一個parse? <br>

```
A : 
```

Q : 裡面的router後面的函數為甚麼不用加()? <br>

```
A : 
```

Q : window.onhashchange的funtion裡for的regexp <br>

```
A : 
```

Q : section的功能和div的功能 <br>

```
A : 
```


# problem:

```
A : <br>
lang 是代表預設語言 <br>
charset="utf-8" , 沒寫的話有些瀏覽器會以為是別種編碼，例如 ISO8859-1，於是就會顯示錯誤，變成亂碼！ <br>
iframe 是網頁裡的一個嵌入視窗，可以嵌入顯示另一頁的內容。 <br>
```


Q : keycode好像被淘汰了，有甚麼可以取代的?? <br>

```
A : https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code
把event.keycod(用數字決定按鍵)改成event.code(用Key?決定按鍵)
```

# Q : 如何控制window.requestAnimationFrame(loop, canvas);的速度?? <br>

```
A : 設callback變數
EX :function startAnimating(fps) {
  fpsInterval = 1000 / fps;
  preTimestamp =  Date.now();
  startTime = preTimestamp;
}

function MainGame(){
    startAnimating(12);//設置fps
    if(init == 1) return;
    SubImg = document.getElementById("SubPicture");
    Img = document.getElementById("picture");
    backImg = document.getElementById("background");
    MonsterImg = document.getElementById("monster");
    canvas = document.getElementById("MyCanvas");
    ctx = canvas.getContext("2d");

    document.addEventListener("keydown", function(event) {//這裡的evt是接收玩家的鍵盤事件
      keystate[event.code] = true//鍵盤按下
    }, true);
    document.addEventListener("keyup", function(event) {
      keystate[event.code] = false;//放開取消事件，避免短期按太多按件
    }, true);

    var loop = function(){ 
      timestamp =  Date.now();//調整速率
      progress = timestamp - preTimestamp;
      
      if (progress > fpsInterval)
      {
        startAnimating(12);
        if(GameStart==1)
        {
          upgrade();
          draw();
        }
        else
        {
          backImg.src = "picture/material/end/0.png";
          ctx.drawImage(backImg, 0, 0, canvas.width, canvas.height);
          ctx.drawImage(Img, x, y, 60, 100);
        }
      }
      window.requestAnimationFrame(loop, canvas);
    }
    window.requestAnimationFrame(loop, canvas);
}
```


Q : 為什麼有些變數類型要用const? <br>

```
A : JS最常用的3種變數類型var(可以後宣告先使用), let(宣告後使用)
const(宣告後如果是數值就會固定，如果是宣告矩陣或class，可以改裡面的值，但不可以改型態)
```

Q : 11.app的tex裡面的var lines = texArea.value.trim().split('\n')是幹嘛的<br>

```
A : trim()代表把texArea.value裡的空白去除，而split('\n')是把裡面的每個字加入矩陣，再用\n分開
```

Q : element.style {}是幹嘛的 <br>

```
A : 指的是現在選取的網頁區域style值，可以勾選看要不要啟用
```

Q : =>箭頭函式是什麼 <br>

```
A : 箭頭基本上是函式的縮寫
EX : f1 = function(n){retrun n+3} 可以用箭頭寫成 f2 = (n) = >n+3
```

Q : https://developer.mozilla.org/zh-TW/docs/Web/API/window/requestAnimationFrame 裡面函式的timeStep為甚麼不用宣告? <br>

```
A : window.requestAnimationFrame()他會把裡面的值傳回一個參數，所以會帶入timeStep
```

Q : ?是指什麼意思(App - blog)(canvus - pinpong)? <br>

```
A : 
```

Q : 我的伺服器為甚麼連不到? <br>

```
A : 
```
