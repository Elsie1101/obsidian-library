
封装，继承，多态
私有/共有/保护型 变量
# 封装：
对象的数学和方法都封在一个类里。
#self像一个指针

```
class Person:
	def __init__(self,name,age):
		self.__name = name
		self.__age = age
	def get_name(self):
		return self.__name
	def set_name(self):
		return self.__name
	
```
```
person = Person("xuan",26)
print(person.get_name())

```
name和age是类的私有变量，在外部不能直接改动访问，要通过分装好的函数来访问。

类：是一个特殊的变量类型
提取出共同特征 放在一起

Person
{name,age,height}
# 继承：
Student
{student_id, class_num,score}
Teacher
{teacher_id}

```
class Animal:
	def __init__(self,name):
		self.name = name   #共有变量，少俩__
		
	def speak(self):
		raise   # 抛出一个异常

a = Animal("haha")
print(a.name)
# haha

class Dog(Animal):   #狗继承Animal类
	def speak(self):   #
		return f"{self.name} says wangwangwang"

dog = Dog("tony")
print (dog.speak())
# tony says wangwangwang
```

# 多态：
接口：
类继承之后，调用相同API，

```
def animal_speak(animal):
	print(animal.speak())
animal_speak(dog)
# tony says wangwangwang

class Cat(Animal):   #狗继承Animal类
	def speak(self):   #
		return f"{self.name} says miao"

cat = Cat("lily")
```

## 多层继承
可以同时继承两个类

如果我想继承Animal类的方法，可以用super方法

```
def __init__(self,name,age):
		self.__name = name
		self.__age = age
```

# 类的专有方法
```
def __init__():

```

e.g.
```
class MyClass:
	def __init__(self,value,data):  #构造函数
		self.value = value
		self.data = {}
	def __del__(self):  #析构函数
		print(f"Delete something")    #一般用在最后，用来删除内存啥的
		# 像C++ 里有int *p= new int[10], 后面要delete *p
	# 打印
	def __repr__(self):
	return f"myclass(value = {self.value})"

	# 按照索引赋值
	def __setitem__(self):

	e.g.
	def __setitem__(self,key,value):
		self.data[key] = value
	def __getitem__(self,key):
		return self.data[key]

	

	# 按照索引赋值
	def __getitem__(self):
	
	def __len__(self):
		return len(self.data)
		
	# 比较函数
	def __cmp__(self,other):
		return # bool值   
		# 重载运算符 可以比较两个对象？ C++
	# 可以用===吗？
	
		
		
		
		
```
