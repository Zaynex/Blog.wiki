1. 创建一个新的空对象，并将设置该对象内部指针`[__proto__]`指向构造函数的原型
2. 将构造函数的执行上下文绑定到新对象上。
3. 返回该空对象。

```
function newObj(constructor){
	var obj = {
		"__proto__": constructor.prototype
	};

	return function(){
		constructor.apply(obj, arguments);
		return obj;
	}
}
```

```

function Person(name){
	this.name = name;
}

function Student(name){
	this.name = name;
}

Person.prototype.eat = function(){
	console.log(this.name + "在赤饭");
}

Student.prototype = newObj(Person)();
Student.prototype.learn = function(){
	console.log(this.name + "在学习");
}

var student = newObj(Student)("xwz");
student.eat();
student.learn();
```

new的做法
```
function Person(name){
	this.name = name;
}

function Student(name){
	this.name = name;
}

Person.prototype.eat = function(){
	console.log(this.name + "在赤饭");
}

Student.prototype = new Person();

Student.prototype.learn = function(){
	console.log(this.name + "在学习");
}

var student = new Student("xwz");
student.eat();
student.learn();
```