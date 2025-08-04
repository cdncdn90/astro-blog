---
title: "js创建对象的三种方式"
description: "JavaScript创建对象的三种方式：字面量、构造函数、Object.create方法的特点和使用场景对比"
pubDate: "Aug 17 2021"
heroImage: "/post_img.webp"
tags: ["javascript", "对象创建", "面向对象"]
---

```html
<!DOCTYPE html>
<html>
  <head>
    <title>TestNewObject</title>
    <script type="text/javascript">
      //创建对象由三种方式
      // 1.字面量创建: let a = {};
      // 2.new: let a = new Object();
      // 3.Object.create()
      // 字面量创建和new关键字创建并没有区别，创建的新对象的__proto__都指向Object.prototype，只是字面量创建更高效一些，少了__proto__指向赋值和this。、

      // Object.create:
      // 语法: Object.create(proto[, propertiesObject])
      // proto是必填参数，是新对象的原型对象。注意，如果这个参数是null，那新对象就彻彻底底是个空对象，没有继承Object.prototype上的任何属性和方法，如hasOwnProperty()、toString()等。

      const person = {
        isHuman: false,
        printIntroduction: function () {
          console.log(`My name is ${this.name}. Am I human? ${this.isHuman}`);
        },
      };
      const me = Object.create(person); // me.__proto__ === person
      me.name = "Matthew"; // name属性被设置在新对象me上，而不是现有对象person上
      me.isHuman = true; // 继承的属性可以被重写
      me.printIntroduction(); // My name is Matthew. Am I human? true

      var a = Object.create(null);
      console.dir(a); // {}
      console.log(a.__proto__); // undefined
      console.log(a.__proto__ === Object.prototype); // false
      console.log(a instanceof Object); // false 没有继承`Object.prototype`上的任何属性和方法，所以原型链上不会出现Object

      // propertiesObject是可选参数，指定要添加到新对象上的可枚举的属性（即其自定义的属性和方法，可用hasOwnProperty()获取的，而不是原型对象上的）的描述符及相应的属性名称。
      var bb = Object.create(null, {
        a: {
          value: 2,
          writable: true,
          configurable: true,
        },
      });
      console.dir(bb); // {a: 2}
      console.log(bb.__proto__); // undefined
      console.log(bb.__proto__ === Object.prototype); // false
      console.log(bb instanceof Object); // false 没有继承`Object.prototype`上的任何属性和方法，所以原型链上不会出现Object

      var cc = Object.create(
        { b: 1 },
        {
          a: {
            value: 3,
            writable: true,
            configurable: true,
          },
        }
      );
      console.log(cc); // {a: 3}
      console.log(cc.hasOwnProperty("a"), cc.hasOwnProperty("b")); // true false 说明第二个参数设置的是新对象自身可枚举的属性
      console.log(cc.__proto__); // {b: 1} 新对象cc的__proto__指向{b: 1}
      console.log(cc.__proto__ === Object.prototype); // false
      console.log(cc instanceof Object); // true cc是对象，原型链上肯定会出现Object

      Object.mycreate = function (proto, properties) {
        function F() {}
        F.prototype = proto;
        let res = new F();
        if (properties) {
          Object.defineProperties(res, properties);
        }
        return res;
      };
      var hh = Object.mycreate({ a: 11 }, { mm: { value: 10 } });
      console.log(hh);
    </script>
  </head>
  <body></body>
</html>
```
