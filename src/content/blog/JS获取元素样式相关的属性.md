---
title: "JS获取元素样式相关的属性"
description: "JavaScript获取DOM元素样式的多种方法：getComputedStyle、style属性、currentStyle等API的使用技巧"
pubDate: "Feb 15 2021"
heroImage: "/post_img.webp"
tags: ["javascript", "dom", "样式", "前端"]
---

```
元素的一些样式属性

clientHeight
clientWidth
这两个属性获取元素的可见宽度和高度
包括内容区和内边距（不包括边框）

offsetHeight
offsetWidth
这两个属性也是获取元素宽高，包括内容区、内边距和边框

offsetParent
会获取到离当前元素最近的开启了定位的祖先元素
如果所有祖先元素都没有开启定位，则返回body

offsetLeft 当前元素相对于其定位父元素的水平偏移量
offsetTop 当前元素相对于其定位父元素的垂直偏移量

scrollWidth
scrollHeight
可以获取元素整个滚动区域的高度和宽度

scrollLeft
scrollTop
可以获取水平/垂直滚动条滚动的距离

当满足scrollHeight - scrollTop == clientHeight，说明垂直滚动条到底了
当满足scrollWidth - scrollLeft == clientWidth，说明水平滚动条到底了
```

```html
<!DOCTYPE html>
<html>
  <head>
    <title>test</title>
    <style type="text/css">
      .outer {
        width: 200px;
        height: 200px;
        background-color: #bfa;
        overflow: auto;
      }

      .inner {
        width: 400px;
        height: 400px;
        background-color: tomato;
      }
    </style>
    <script type="text/javascript">
      window.onload = function () {
        // body...
        var btn = document.getElementById("show");
        var outer = document.getElementsByClassName("outer")[0];
        var inner = document.getElementsByClassName("inner")[0];
        btn.onclick = function () {
          console.log(outer.scrollTop, outer.scrollLeft);
          outer.client = 100;
        };
      };
    </script>
  </head>
  <body>
    <button id="show">click</button>
    <div class="outer">
      <div class="inner"></div>
    </div>
  </body>
</html>
```
