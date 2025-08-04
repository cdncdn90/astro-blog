---
title: "纯css实现多行文本'展开收起'"
description: "纯CSS实现多行文本展开收起功能：兼容性处理、伪元素技巧、动画效果等实用CSS技巧"
pubDate: "Aug 10 2021"
heroImage: "/post_img.webp"
tags: ["css", "文本处理", "前端"]
---

**参考掘金文章 [CSS 实现多行文本“展开收起”](https://juejin.cn/post/6963904955262435336 "CSS 实现多行文本“展开收起”")实现**

##### 第一个版本是在 chrome 下，基于-webkit-box，-webkit-line-clamp 实现的文本溢出。但是在 safari firefox 会出现问题。

```html
<!-- chrome下实现多行文本“展开收起”，但在firefox safari下有兼容问题 -->
<!DOCTYPE html>
<html>
  <head>
    <title>Overflow</title>
    <style>
      .wrapper {
        display: flex;
      }
      .text {
        display: -webkit-box;
        -webkit-line-clamp: 3;
        -webkit-box-orient: vertical;
        overflow: hidden;
      }
      .text::before {
        content: "";
        float: right;
        height: 100%;
        margin-bottom: -20px;
      }
      .text::after {
        content: "";
        width: 100%;
        height: 100%;
        position: absolute;
        background: white;
      }
      .btn {
        float: right;
        clear: both;
        color: dodgerblue;
        cursor: pointer;
        padding: 0 8px;
      }
      .exp {
        display: none;
      }
      .exp:checked + .text {
        -webkit-line-clamp: 999; /*设置一个足够大的行数就可以了*/
      }
      .btn::after {
        content: "展开";
      }
      .exp:checked + .text .btn::after {
        content: "收起";
      }
      .exp:checked + .text::after {
        visibility: hidden;
      }
    </style>
  </head>
  <body>
    <div class="wrapper">
      <input type="checkbox" id="exp" class="exp" />
      <div class="text">
        <label class="btn" for="exp"></label>
        <span>
          沿着荷塘，是一条曲折的小煤屑路。这是一条幽僻的路；白天也少人走，夜晚更加寂寞。荷塘四面，长着许多树，蓊蓊郁郁的。路的一旁，是些杨柳，和一些不知道名字的树。没有月光的晚上，这路上阴森森的，有些怕人。今晚却很好，虽然月光也还是淡淡的。路上只我一个人，背着手踱着。这一片天地好像是我的；我也像超出了平常的自己，到了另一个世界里。我爱热闹，也爱冷静；爱群居，也爱独处。像今晚上，一个人在这苍茫的月下，什么都可以想，什么都可以不想，便觉是个自由的人。白天里一定要做的事，一定要说的话，现
          在都可不理。这是独处的妙处，我且受用这无边的荷香月色好了。
        </span>
      </div>
    </div>
  </body>
</html>
```

##### 第二个版本是兼容版本，先固定 line-height，就可以通过高度控制展示行数，然后通过伪元素实现三个点

```html
<!-- 兼容实现多行文本“展开收起” -->
<!-- 兼容问题主要是由于 display: -webkit-box 引起的，设置该属性后，原本的文本好像变成了一整块，浮动元素也无法产生环绕效果，去掉之后浮动就正常了 -->
<!-- 所以解决兼容问题就是实现不使用 display: -webkit-box 实现多行截断的效果 -->
<!DOCTYPE html>
<html>
  <head>
    <title>Overflow-Pro</title>
    <style>
      .wrapper {
        display: flex;
      }
      /*modify*/
      .text {
        /*display: -webkit-box;
			-webkit-line-clamp: 3;
			-webkit-box-orient: vertical;*/
        overflow: hidden;
        line-height: 1.5;
        overflow: hidden;
        transition: 0.3s max-height;
      }
      /*add*/
      [line-clamp="3"] {
        max-height: 4.5em;
      }
      /*add*/
      [line-clamp="5"] {
        max-height: 7.5em;
      }
      .text::before {
        content: "";
        float: right;
        height: 100%;
        margin-bottom: -20px;
      }
      .text::after {
        content: "";
        width: 100%;
        height: 100%;
        position: absolute;
        background: white;
      }
      .btn {
        float: right;
        clear: both;
        color: dodgerblue;
        cursor: pointer;
        padding: 0 8px;
        /*modify*/
        line-height: 1;
      }
      /*add*/
      .btn::before {
        content: "...";
        position: absolute;
        color: #333;
        transform: translateX(-100%);
      }
      .exp {
        display: none;
      }
      /*modify*/
      .exp:checked + .text {
        /*-webkit-line-clamp: 999; /*设置一个足够大的行数就可以了*/

        /*这里可以设置一个合适的具体值，实现动画效果*/
        max-height: none;
      }
      .btn::after {
        content: "展开";
      }
      .exp:checked + .text .btn::after {
        content: "收起";
      }
      /*add*/
      /*兼容版本由于前面的省略号是模拟出来的，不能自动隐藏，所以需要额外来处理*/
      .exp:checked + .text .btn::before {
        visibility: hidden; /*在展开状态下隐藏省略号*/
      }
      .exp:checked + .text::after {
        visibility: hidden;
      }
    </style>
  </head>
  <body>
    <div class="wrapper">
      <input type="checkbox" id="exp" class="exp" />
      <div class="text" line-clamp="3">
        <label class="btn" for="exp"></label>
        <span>
          沿着荷塘，是一条曲折的小煤屑路。这是一条幽僻的路；白天也少人走，夜晚更加寂寞。荷塘四面，长着许多树，蓊蓊郁郁的。路的一旁，是些杨柳，和一些不知道名字的树。没有月光的晚上，这路上阴森森的，有些怕人。今晚却很好，虽然月光也还是淡淡的。路上只我一个人，背着手踱着。这一片天地好像是我的；我也像超出了平常的自己，到了另一个世界里。我爱热闹，也爱冷静；爱群居，也爱独处。像今晚上，一个人在这苍茫的月下，什么都可以想，什么都可以不想，便觉是个自由的人。白天里一定要做的事，一定要说的话，现
          在都可不理。这是独处的妙处，我且受用这无边的荷香月色好了。
        </span>
      </div>
    </div>
  </body>
</html>
```
