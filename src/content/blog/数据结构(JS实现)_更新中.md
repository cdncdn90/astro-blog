---
title: "数据结构(JS实现) 更新中"
description: "JavaScript实现常见数据结构：栈、队列、链表、树等核心数据结构的实现原理和代码示例"
pubDate: "Mar 19 2022"
heroImage: "/post_img.webp"
tags: ["javascript", "数据结构", "算法"]
---

## 1.栈 Stack

栈 是一种受限的线性结构
先进后出 后进先出 LIFO(LAST IN FIRST OUT)
只允许在栈顶端插入删除

### 代码实现:

```javascript
class Stack {
  constructor() {
    this.value = [];
  }

  push(item) {
    this.value.push(item);
  }

  pop() {
    return this.value.pop();
  }

  peek() {
    return this.value[this.value.length - 1];
  }

  isEmpty() {
    return this.value.length === 0;
  }

  toString() {
    let str = "";
    for (let i = 0; i < this.value.length; i++) {
      str += this.value[i] + ",";
    }
    return str;
  }
}
```

### 使用此结构实现一个 一个十进制转二进制的功能

```javascript
function dec2bin(num) {
  let stack = new Stack();
  while (num > 0) {
    stack.push(num % 2);
    num = Math.floor(num / 2);
  }
  let str = "";
  while (!stack.isEmpty()) {
    str += stack.pop();
  }
  return str;
}

console.log(dec2bin(100));
```

## 2.队列 Queue

队列 是一种受限的线性结构
先进先出 FIFO(FIRST IN FIRST OUT)
只允许在后端插入元素 在前端删除元素，类似排队

### 代码实现

```javascript
class Queue {
  constructor() {
    this.value = [];
  }

  enqueue(item) {
    this.value.push(item);
  }

  dequeue(item) {
    return this.value.shift();
  }

  front() {
    return this.value[0];
  }

  isEmpty() {
    return this.value.length === 0;
  }

  size() {
    return this.value.length;
  }

  toString() {
    let str = "";
    for (let i = 0; i < this.value.length; i++) {
      str += this.value[i] + " ";
    }
    return str;
  }
}
```

### 使用此结构实现一个 一个击鼓传花游戏

```javascript
//假设有一群人，给定一个数字。
//由某人开始，从1向后报数，报到给定的那个数字时，报到此数的人淘汰，
//由下一个人继续从1开始报数 直到剩下最后一个人

//arr - 参与游戏的人的数组，target - 给定的目标数字
function game(arr, target) {
  let queue = new Queue();

  for (let item of arr) {
    queue.enqueue(item);
  }

  while (queue.size() > 1) {
    for (let i = 1; i < target; i++) {
      queue.enqueue(queue.dequeue());
    }
    queue.dequeue();
  }

  return queue.front();
}

console.log(game(["a", "b", "c", "d", "e", "f"], 5));
```

## 3.优先级队列

优先级队列
在插入一个元素的时候会考虑该数据的优先级，和其他数据优先级进行比较
比较完成后，可以得出这个元素在队列中正确的位置
其他处理方式 跟基本的队列一样

### 代码实现

```javascript
class priorityElement {
  constructor(element, priority) {
    this.element = element;
    this.priority = priority;
  }
}

class PriorityQueue {
  constructor() {
    this.values = [];
  }

  enqueue(element, priority) {
    let ele = new priorityElement(element, priority);

    let start = 0;
    let end = this.values.length - 1;

    while (start <= end) {
      // 二分查找 比较优先级
      let mid = Math.floor((start + end) / 2);
      if (this.values[mid].priority >= priority) {
        end = mid - 1;
      } else {
        start = mid + 1;
      }
    }
    this.values.splice(start, 0, ele);
  }
  //... 其他方法与Queue相同
}

let queue = new PriorityQueue();
queue.enqueue("33", 7);
queue.enqueue("323", 8);
queue.enqueue("343", 5);
queue.enqueue("353", 9);
queue.enqueue("363", 2);
console.log(queue);
```

## 4.链表

### 代码实现

```javascript
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
    this.length = 0;
  }

  //向链表尾部追加数据 分两种情况：链表为空 / 不为空
  append(data) {
    let node = new Node(data);
    if (this.length === 0) {
      this.head = node;
    } else {
      let current = this.head;
      while (current.next) {
        current = current.next;
      }
      current.next = node;
    }
    this.length++;
  }

  //获取某个位置的节点
  get(position) {
    if (position < 0 || position >= this.length) throw new Error("unvalid");
    let current = this.head;
    while (position > 0) {
      position--;
      current = current.next;
    }
    return current;
  }

  //在链表某个位置插入数据
  insert(position, data) {
    if (position < 0 || position > this.length) throw new Error("unvalid");
    let node = new Node(data);
    if (position === 0) {
      node.next = this.head;
      this.head = node;
    } else {
      let previousNode = this.get(position - 1);
      let nxtNode = previousNode.next;
      previousNode.next = node;
      node.next = nxtNode;
    }
    this.length++;
  }

  //获取元素所在的索引
  indexOf(data) {
    let current = this.head;
    let index = 0;
    while (current) {
      if (current.data === data) {
        return index;
      }
      index++;
      current = current.next;
    }
    return -1;
  }

  // 修改某个位置的元素
  update(position, data) {
    if (position < 0 || position > this.length) throw new Error("unvalid");
    let currentNode = this.get(position);
    currentNode.data = data;
  }

  // 从特定位置移除一项
  removeAt(position) {
    if (position < 0 || position > this.length) throw new Error("unvalid");
    let current = this.head;
    if (position === 0) {
      this.head = this.head.next;
    } else {
      let index = 0,
        previous = null;
      while (index++ < position) {
        previous = current;
        current = current.next;
      }
      previous.next = current.next;
    }
    this.length -= 1;
    return current.data;
  }

  // 从列表中移除一项
  remove(data) {
    let position = this.indexOf(data);
    return this.removeAt(position);
  }

  size() {
    return this.length;
  }

  isEmpty() {
    return this.length === 0;
  }

  toString() {
    let str = "";
    let current = this.head;
    while (current) {
      str += current.data + " ";
      current = current.next;
    }
    return str;
  }
}

let linkedList = new LinkedList();
linkedList.append("111");
linkedList.append("222");
linkedList.append("333");
linkedList.append("444");

linkedList.insert(3, "999");
linkedList.update(4, "551");
linkedList.removeAt(1);

console.log(linkedList);
```
