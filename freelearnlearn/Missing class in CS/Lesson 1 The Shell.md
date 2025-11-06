bash or born again shell

## shell prompt单一文件操作

1. can be cunstomorized(colors,)
2. `date`  will show the exact time
3. `echo`   will repeat the content  
    `echo hello`  -->  `hello`
    `ehco "hello world"`
    `echo Hello\ World`
* parameters are seperated by spaces
4. 环境变量environmental variable
5. `echo $PATH`   显示我的电脑上shell会搜索的所有路径，找文件找路径啥的
6. `which echo`  which使用来搜索后面跟着的程序的路径  运行实例-->/usr/bin/echo
7. path 是在电脑上命名文件的方式，win系统被"\" 分割, Linux类系统因为都在root下所以用“/"分割
8. 绝对路径absolute path： full path
9. 相对路径relatively path： 相对于现在所在文件夹的路径
10. `pwd`  as present working directory or print working directory 打印我现在所在的路径文件夹
11. `cd /home`  change directory
12. `.` means current directory, `..` means parent directory父目录 
13. `cd ./home`  使用相对路径来变更路径
14. `../../../../../../bin/echo world` 这个命令的目的是通过相对路径找到系统的 `echo` 命令，然后输出参数 `world`。这通常用于测试路径解析或验证某个命令是否可执行。
15. `ls`  list 列出所有该目录下的所有文件  也可以`ls..`  父目录
16. `cd` change directory     `cd ~`  去主目录home directory  `cd -` 去上一个你在的目录下  `cd/`  将当前工作目录更改为系统的根目录
17. `--help`   这个帮助打印出改该命令的所有参数和flags   `ls --help`
18. usually -和一个不带value的值叫做flags，  -a    -l
		  -和一个带value的值叫做options     -C[=red]
		-l   use a long listing format   通常很有用，list 目录 as 长列表，会有更多的信息like时间 
19. 如果只对文件夹中的文件有w权限permission，但是对文件所在的文件夹没有w权限，那么能做的只有清空文件，改写文件，而不能删除文件
20. `mv`  move   用于将一个文件从一个名称更改为另一个名称或将它移动到另一个位置。<br>例如 `mv dot.md foo.md`  <br>具体含义<br> 重命名文件：如果 `dot.md` 和 `foo.md` 都在同一个目录下，那么这个命令会把 `dot.md` 重命名为 `foo.md`。<br>移动文件：如果 `foo.md` 是一个不同目录的路径，比如 `/path/to/foo.md`，那么这个命令会把 `dot.md` 移动到这个新目录，并且重命名为 `foo.md`。
21. `cp`  copy  两个arguments   `cp dot.md ../food,md`
22. `rm` remove  `rm ../food.md`  只能删除文件不能删除文件夹<br>如果想要使用删除文件夹，要用`rm -r folder`  意思是recursively删除<br>还有一个指令`rmdir` 也是用于删除文件夹，但是只能删除内容为空的文件夹
23. `mkdir`  如果输入`mkdir My Photo` 不加引号的话，会创建两个文件夹，一个叫My，一个叫Photo
24. `man` manual pages 手册程序，其他程序的名称作为参数<br>`man ls` 可以显示ls的手册，类似`ls --help` 


## shell做文件之间交互操作
**要使用stream的概念**<br>一般主要有两个stream：一个input stream（默认是键盘，在terminal中的输入），一个output stream（程序运行之后的print，也是在terminal的输出）
1. 我们可以使用尖括号angle bracket <>来改变stream的位置 <br>1.  `echo hello > hello.txt`   把echo出来的Hello打印到文件hello.txt当中，这会自动在当前目录下创建一个hello.txt的文件，之后可以使用`cat hello.txt`来看输出。<br>2.`cat < hello.txt` 使用 `cat` 命令读取 `hello.txt` 文件的内容，并将内容显示在终端上。<br>3.两者可以结合起来使用，如果我现在不想使用 `cp`来复制文件,`cat < hello.txt > hello2.txt` 这时不会print出内容，但是如果继续使用`cat hello2.txt`,会出现hello。<br>4. `cat <hello.txt>>hello2.txt`  这里的>>意思的append，如果只是>的话，只会重写文件内容。<br>5. `|`叫做pipe，可以用于文本和图像。用于将前一个命令的输出作为下一个命令的输入。输入放在右边  `ls -l|tail -n1` 右侧tail的意思是列出输出的最后几行，`-n`是一个参数，这里意思是一个组合命令，用于列出当前目录中最后一个文件或目录的详细信息。这个命令可以用于快速查看某个目录中最后一个文件或目录的信息。在这个指令中ls和tail互相是不认识的<br> `ls -l / |tail -n1 > ls.txt`对于这个指令再cat ls.txt就会得到输出
2. `curl --head --silent goodle.com | grep -i content-length`
3. `curl --head --silent goodle.com | grep -i content-length | cut --delimiter=' ' -f2`
`sudo` 在根目录root下，as super user
`cd sys` 核心参数目录   `cd intel_backlight/`可以控制背光  then `cat brightness` 可以看明亮度  `cat max_brightness`   然后 `echo 500>brightness` 但是不行没有权限 `sudo echo`也不行
`# echo 1 > /sys/net/ipv4_forward`
`sudo su`指令可以让你成为超级用户，这时的用户名也会从本人变为root， $ 变成# ， 然后就可以echo调节亮度了
或者不成为超级用户，输入`echo 1060 | sudo tee brightness` 也行
`tee` 把内容写入文件存文件并标准输出
`sudo find -iname '*brightness' `
`cd leds/` 也能看到亮度
`cd input4\:\:scrolllock/ ` 滚动锁定键盘？
`xdg-open lecture.html` 可以打开文件或 URL，并使用系统的默认应用程序来处理这些文件或 URL












 

