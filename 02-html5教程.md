# 1、初始html5

## 1.1 什么是 HTML5

HTML 4.01的上一个版本诞生于 1999 年。自从那以后，Web 世界已经经历了巨变。

HTML5 是下一代 HTML 标准，大部分现代浏览器已经具备了某些 HTML5 支持



## 1.2，新特性

- 用于绘画的 canvas 元素
- 用于媒介回放的 video 和 audio 元素
- 对本地离线存储的更好的支持
- 新的特殊内容元素，比如 article、nav、aside、header、footer、figure与figcaption
- 新的表单控件，比如 calendar、date、time、email、url、search

# 2，Canvas

## 2.1 canvas

- canvas 元素用于图形的绘制
- canvas 标签只是图形容器，您必须使用js脚本来绘制图形

## 2.2 创建画布

### 2.2.1 设置标签

```
<canvas id="myCanvas" width="200" height="100"></canvas>
```

 标签通常需要指定一个id属性 (脚本中经常引用), width 和 height 属性定义的画布的大小

### 2.2.2 绘制

canvas 元素本身是没有绘图能力的。所有的绘制工作必须在 JavaScript 内部完成

获得canvas元素

```
let c=document.getElementById("myCanvas");
```

获得画笔

```
let paint=c.getContext("2d");
```

设置颜色

```
paint.fillStyle="#FF0000";
```

画出矩形

```
paint.fillRect(0,0,150,75);
```

## 2.3 绘制图形

获得canvas元素

```
let c=document.getElementById("myCanvas");
```

获得画笔

```
let paint=c.getContext("2d");
```

绘制图形

```
ctx.drawImage(img,10,10);
```

## 2.4 作业

# 3，多媒体

## 3.1 视频

video元素提供了 播放、暂停和音量控件来控制视频

### 3.1.1 标签控制

```
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.ogg" type="video/ogg">
  您的浏览器不支持 HTML5 video 标签。
</video>
```

### 3.1.2 代码控制

#### 3.1.2.1设置标签

```
 <video id="video1" width="420">
    <source src="mov_bbb.mp4" type="video/mp4">
    <source src="mov_bbb.ogg" type="video/ogg">
    您的浏览器不支持 HTML5 video 标签。
  </video>
```

#### 3.1.2.2播放与暂停

```
myVideo.paused//如果暂停，就返回true
myVideo.play()//播放
myVideo.pause(); 暂停
```

#### 3.1.2.3尺寸设置

```
myVideo.width=560; 
myVideo.height=600；
```

## 3.2 音频

如需在 HTML5 中播放音频，你需要使用以下代码：

```
<audio controls>
  <source src="horse.ogg" type="audio/ogg">
  <source src="horse.mp3" type="audio/mpeg">
您的浏览器不支持 audio 元素。
</audio>
```

# 4，离线存储

客户端存储数据的两个对象为：

- localStorage - 用于长久保存整个网站的数据，保存的数据没有过期时间，直到手动去除。
- sessionStorage - 用于临时保存同一窗口(或标签页)的数据，在关闭窗口或标签页之后将会删除这些数据。

## 4.1 localStorage 对象

localStorage 对象存储的数据没有时间限制

### 4.1.1 保存数据

```
localStorage.name="存储数据";
```

#### 4.1.2 移除数据

```
localStorage.removeItem("name");
```

#### 4.1.3 读取数据

```
localStorage.getItem(name);
```

#### 4.1.4 删除所有数据

```
localStorage.clear();
```

## 4.2 sessionStorage 对象

sessionStorage 方法针对一个 session 进行数据存储。当用户关闭浏览器窗口后，数据会被删除。





## 4.3 作业

# 5，新的语义元素

## 5.1 article

标签定义独立的内容

```
<article>
  <h1>内容标签</h1>
  <p>这是一个内容标签。</p>
</article>
```

## 5.2 nav

标签定义导航链接的部分

```
<nav>
    <a href="/html/">HTML</a> |
    <a href="/css/">CSS</a> |
    <a href="/js/">JavaScript</a> |
    <a href="/jquery/">jQuery</a>
</nav>
```

## 5.3 aside

aside 标签的内容应与主区域的内容相关

```
<p>My family and I visited The Epcot center this summer.</p>
 
<aside>
  <h4>Epcot Center</h4>
  <p>The Epcot Center is a theme park in Disney World, Florida.</p>
</aside>
```

## 5.4 header

描述了文档的头部区域

```
<article>
  <header>
    <h1>Internet Explorer 9</h1>
    <p><time pubdate datetime="2011-03-15"></time></p>
  </header>
  <p>Windows Internet Explorer 9(缩写为 IE9 )是在2011年3月14日21:00发布的</p>
</article>
```

## 5.5 footer

描述了文档的底部区域

```
<footer>
  <p>Posted by: Hege Refsnes</p>
  <p><time pubdate datetime="2012-03-01"></time></p>
</footer>
```

## 5.6 figure与figcaption

figure：标签规定独立的流内容（图像、图表、照片、代码等等）

figcaption：定义元素的标题，应该被置于 "figure" 元素的第一个或最后一个子元素的位置

```
<figure>
  <img src="img_pulpit.jpg" alt="The Pulpit Rock" width="304" height="228">
  <figcaption>Fig1. - The Pulpit Pock, Norway.</figcaption>
</figure>
```


