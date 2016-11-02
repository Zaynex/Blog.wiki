## new做了啥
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

## Object.create()
本名原型继承，道格拉斯发明。借助原型基于已有的对象创建新对象
```
function object(o){
	function F(){};
	F.prototype = o;
	return new F();
}
```
新建一个临时性的构造函数，然后将构造函数的原型  =  o。 那就是o这个对象里的所有原型都可以被`F`访问到了！最后返回F的实例。
从本质上讲就是object()执行了一次浅复制。也就是说，F 和 o 是息息相关的，深度复制就是两个完全独立的引用类型了。

## new 和 object.create
那么object.create到底有何优势？

```
var Person = {
	name: "",
	eat: function(){
		console.log(this.name + "在赤饭");
	}
};

var student = new Person;
```

new 后面必须是一个构造函数，如果是一个普通函数对象构造的新对象，会被拒绝！
但是由于Object.create()内部已经维护了构造函数,所以在这里可以使用，这也是它灵活之处。
```
var Person = {
	name: "",
	eat: function(){
		console.log(this.name + "在赤饭");
	},
};

// var student = new Person;

var student = Object.create(Person);
student.name = "xwz";
student.eat();
```

Object.create 还能传递第二参数，该参数是一个属性列表，能够初始化或者添加新对象的属性，则更加丰富了创建的对象时的灵活性和扩展性，也正是由此功能， Object.create 的内部实现不需要向临时构造函数传递参数.
```
var student = Object.create(Person, {
	name: {value:"xwz", writeable: false}
});
student.name = "nohupo";
student.eat();
```

### Object.create后参数要求
与[Object.defineProperty()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)中第二个参数传递相同
- configurable
当且仅当该属性的 configurable 为 true 时，该属性描述符才能够被改变，也能够被删除。默认为 false。
- enumerable
当且仅当该属性的 enumerable 为 true 时，该属性才能够出现在对象的枚举属性中。默认为 false。
数据描述符同时具有以下可选键值：

- value
该属性对应的值。可以是任何有效的 JavaScript 值（数值，对象，函数等）。默认为 undefined。
- writable
当且仅当该属性的 writable 为 true 时，该属性才能被赋值运算符改变。默认为 false。