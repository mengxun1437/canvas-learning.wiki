# Canvas 学习笔记



> **Canvas**是前端图形化学习的一个重点课题，学好canvas能够从底层更好的理解图形化方面的前端知识，为后续的 **Web3D** 方向的学习打下良好的基础
>
> 在接下来的时间里，我会通过阅读《HTML5 Canvas核心技术 之 图形、动画与游戏开发》这本书来进行Canvas的学习，按照笔者的思路进行代码实践，并将学习中的收获记录出来



你可以通过我的[个人博客](https://mengxun1437.github.io)或者此项目的[Wiki文档](https://github.com/mengxun1437/canvas-learning/wiki)进行查看

## 2022-07
### 2022-07-30

#### 简单例子入门了解

先贴代码

```html
index.html

<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="" />
    <meta name="keywords" content="" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>A Simple Canvas Example</title>

    <style>
      body {
        background: #dddddd;
      }

      #canvas {
        margin: 10px;
        padding: 10px;
        background: #ffffff;
        border: thin inset #aaaaaa;
      }
    </style>
  </head>

  <body>
    <canvas id="canvas" width="600" height="300"> Canvas not supported </canvas>

    <script src="index.js"></script>
  </body>
</html>
```

```js
index.js

const canvas = document.getElementById("canvas");
const context = canvas.getContext("2d");

// 设置字体
context.font = "38pt Arial";

/**
 * fillText 使用fillStyle来填充文本中的字符
 * strokeText 使用strokeStyle来描绘字符的轮廓线
 * fillStyle和strokeStyle可以是Css格式的颜色、渐变色或者是图案
 * fillText和strokeText的3个变量分别是 1.文本 2.文本横坐标 3.文本纵坐标
 */
context.fillStyle = "cornflowerblue";
context.strokeStyle = "blue";
context.fillText(
  "Hello Canvas",
  canvas.width / 2 - 150,
  canvas.height / 2 + 15
);
context.strokeText(
  "Hello Canvas",
  canvas.width / 2 - 150,
  canvas.height / 2 + 15
);

```

通过示例代码，我们可以绘制出如下图所示的Canvas图像

![代码样例效果图](https://raw.githubusercontent.com/mengxun1437/oss/oss/oss/202207300505380.png)

注释掉fillText和strokeText的代码可以很容易发现它们的作用

![注释掉fillText的效果](https://raw.githubusercontent.com/mengxun1437/oss/oss/oss/202207300507183.png)

![注释掉strokeText的效果](https://raw.githubusercontent.com/mengxun1437/oss/oss/oss/202207300508996.png)

通过这个例子可以发现Canvas有着有趣且丰富的API提供给开发者，看到图像被绘制在浏览器上的那一刻，是不是有辣么一点激动？那么也开始你的Canvas学习之旅吧



#### Canvas元素的宽高

canvas元素的默认宽高是300*150个屏幕像素，可以通过指定canvas元素上的width和height属性来改变canvas元素的宽高，也可以通过css来改变宽高，但是这两者有区别。

canvas元素有两套尺寸，一个是元素本身的大小，一个是元素绘图表面的大小。通过css改变的是元素本身的大小，而设置canvas元素的宽高，会同时改变元素的本身大小和元素绘图表面的大小。

如果使用css来修改canvas元素的宽高，元素的绘图表面大小和元素大小可能不符合，那么浏览器会对元素的绘图表面进行缩放，来使之符合前者，这样会导致比较奇怪的效果出现。

