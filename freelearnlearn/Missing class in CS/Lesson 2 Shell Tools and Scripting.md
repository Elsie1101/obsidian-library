
for 避免重复工作（查找代码片段）
1.```
```
>>> foo=bar
>>> echo $foo
bar
```
谨慎使用space  `foo = bar`就不太行， 会报错command not found：foo
2.声明str类型
```
>>> echo "Hello"
Hello
>>> echo 'Hello'
Hello
>>> echo "Value is $foo"
Value is bar
>>> echo 'Value is $foo'
Value is $foo
```
声明简单str时两个引号一个作用，但是有function的时候会有区别
3.定义函数
```这是一个已经定义好的函数
mcd(){
	makdir -p "$1"
	cd "$1"
	}
```
here "$1" is like an argv, the 1st item of the array argv will contain the argument, in bash it's $1.  
above function is defined in a shell文档
```
>>> vim mcd.sh
>>> source mcd.sh     # 这里mcd功能已经被成功定义了
>>> mcd test
/test >>> cd ..
>>>
```
$0 代表脚本名称   $2 - $9 是bash脚本采用的第二个到第九个参数
$? 将为我提供上一个命令的错误代码
$_ 将获取上一个命令的最后一个参数