---
title: "Dart — 面向对象的一些高级特性"
description: "理解Dart面向对象高级特性：继承、抽象类、接口、混入等高级语法和设计模式"
pubDate: "Nov 05 2019"
heroImage: "/post_img.webp"
tags: ["dart", "面向对象", "继承", "移动端"]
---

### 1.继承 关键字 extends

子类继承父类可见的属性和方法 不会继承构造方法
子类可以复写父类的方法 getter setter
单继承 多态

```js
class Person{
	String name;
	int age;
	String _birthday;

	bool get isAdult => age >= 18;

	void run(){
		print("Person run...");
	}
}

class Student extends Person{
	void study(){
		print("Student study...");
	}

	//复写
	bool get isAdult => age >= 15;

	void run(){
		print("Student run...");
	}
}

void main(){
	Person person = new Student();

}
```

#### 继承中的构造方法

子类的构造方法默认调用父类的无名无参构造方法
父类没有无名无参的构造方法时 子类需要显式调用父类构造方法

```js
class Person{
	String name;
	Person(this.name);
	Person.withName(this.name);
}

class Student extends Person{
	int age;
	Student(String name) : super(name);
}

void main(){
	Person person = new Student("Niko");
	print(student.name);
}
```

#### 构造方法执行顺序

父类的构造方法在子类构造方法体开始执行的位置调用
如果有初始化列表，初始化列表会在父类构造方法之前执行

```js
class Person{
	String name;
	Person(this.name);
	Person.withName(this.name);
}

class Student extends Person{
	int age;
	final String gender;
	Student(String name,String gen) : gender = gen, super(name);
}

void main(){
	Person person = new Student("Niko","Male");
	print(student.name);
}
```

### 2.抽象类

关键字 abstract 不能被实例化
抽象方法不用 abstract 修饰 无实现
抽象类可以没有抽象方法
有抽象方法的类一定得声明为抽象类

```js
abstract class Person{
	void show();
}

class Student extends Person{
	void run(){
		print("run...");
	}
}

void main(){
	var person = new Student();
	student.run();
}
```

### 3.接口

类和接口是统一的 类就是接口
每个类都隐式定义了一个包含所有实例成员的接口
如果是复用已有类的实现 使用继承（extends）
如果只是使用外在方法 使用接口（implements）
推荐使用抽象类实现接口

```js
class Student implements Person {
  //里面复写Person所有的属性及方法
}
```

### 4.Mixins

类似于多继承 实在多类继承中重用一个类代码的方式
作为 mixin 的类不能有显式声明的构造方法
作为 mixin 类 只能继承自 Object

```js
class A{
	void a(){print("A.a()...")}
}
class B{
	void a(){print("B.a()...")}
	void b(){print("B.b()...")}
}
class C{
	void a(){print("C.a()...")}
	void b(){print("C.b()...")}
	void c(){print("C.c()...")}
}
//B,C为mixin
class D extends A with B,C{

}

class E = A with B;
//跟mixin顺序有关 方法名相同会调用后面的
void main(){
	var d = new D();
	d.a();
}
```

#### 操作符复写

操作符复写需要在类中定义
如果复写 == 还需要复写 hashCode 的 getter 方法

```js
class Person{
	int age;

	Person(this.age);

	bool operator > (Person person){
		return this.age > person.age;
	}

	int operator [](String str){
		if("age" == str){
			return age;
		}
		return null;
	}
}

void main(){
	var person1 = new Person(12);
	var person1 = new Person(13);

	print(person1 > person2);

	print(person1["age"]);
}
```
