#### **2.3 技术关系与流程**

1. **Noisy Channel Model** 是拼写改正的总体框架。
2. **Edit Distance 和 Jaccard** 用于评估拼写错误单词与词典单词的相似性，生成候选词。
3. **Bigram 和 N-Gram Overlap** 用于评估拼写错误单词的合理性，并结合上下文改正真实单词。
4. **Candidate Ranking** 结合语言模型和概率模型选择最优改正。


index相当于一个字典的形式：dictionary+postings，用pointer连接
term一般char[20]，20 bytes

| term          | document frequency | pointer to posting list |
| ------------- | ------------------ | ----------------------- |
| 20 bytes char | 4/8 bytes int      | 指针 4/8 bytes            |
a) hash哈希表【只适合精确查找】
每个term被哈希为一个整数int
理想的话只需要O（1）的时间就可以找到
cons：不能近似或者前缀查找；

b）Tree 【查找以xxx开头的term】
要求字母有标准的顺序
![[Pasted image 20241201150952.png]]
每个节点node都是一个范围
binary tree， B-trees自平衡搜索树
cons：比较慢 O（logM）for balanced tree
>真题
>![[Pasted image 20241201153847.png]]
>最快的dict构建方式：一共就是hash table和tree这两种
>选hash table

![[Pasted image 20241201154045.png]]
涉及到 * 这个符号，表示通配符（表示任何字符）
可以用这个query结合tree来进行前缀搜索
【后缀搜索：做反转：将要搜索的词变成nom*，然后terms（也就是dict部分）也反转，构建一个翻转树】，然后重复前缀查找的步骤，之后把找到的term反转回去。
&如果是中间存在通配符的话，就是进行两次查找，前缀一次，后缀一次，但是成本很大，且会有假阳性

为了更好的解决这类问题，我们引出
### Permuterm index 【一般都是填空题】
![[Pasted image 20241201163823.png]]
在query word的结尾加上$（也是一个通配符） ,然后进行轮转
然后就可以把任何形式都转换成前缀查找的形式，把 * 转去最后。找到之后基于$的定位再还原出单词

对第四个：进行一次轮换之后是P*$ * , 后面三个可以合成一个通配符
对于最后一个：可以看做是P * R 和 * Q * 的组合，用AND连接
然后对两个部分分别做 $ 处理，变成(R $ P * )AND( Q * )
>sample
>![[Pasted image 20241201183558.png]]
>ng$s*

接下来看一下变形：
![[Pasted image 20241201184619.png]]
在起始和末尾加上通配符，然后两两一组
对每个词的bigram去构建二层索引，形式如下：
![[Pasted image 20241201184922.png]]
dict是bigram，postings是每一个包含bigram的词的index，包括该term本身和这个term的inverted index
最后求交集得出结果

## Part 2 Spelling Correction
![[Pasted image 20241201190624.png]]
两大类！query word是否可以在字典中找到
纯错词    拼写错误     同音词/上下文

B. Spelling Correction and Noisy Channel【常用模式】
Noisy Channel
![[Pasted image 20241201191033.png]]
w尖儿 是最可能的正确单词 argument of the max 使得这个函数达到最大值的值。

a) Non-word spelling error example
错误单词：acress
1. Candidate （V）generation
![[Pasted image 20241201200944.png]]
edit distance编辑距离：字母错误ae  or发音问题kc
![[Pasted image 20241201201300.png]]
上面三种操作都是对correct word去做操作，w
![[Pasted image 20241201201426.png]]
80%的errors是在edit distance 1，几乎所有errors都在distance 2以内
- 我们也允许insertion操作中插入space和hyphen连字符
![[Pasted image 20241201202321.png]]
![[Pasted image 20241201191033.png]]recall，现在我们已经有P（w）了，现在我们缺少第一部分edit probability
![[Pasted image 20241201210934.png]]
P=c被替换成w的可能性/正确的character所有可能的情况
![[Pasted image 20241201211145.png]]
![[Pasted image 20241201211212.png]]
大致了解就行，考试的时候会给提示告诉我们怎么读表，一般不考，因为计算量比较大

得到两个概率后做乘积得到结果
![[Pasted image 20241201211339.png]]
可以看到最后一列这两个值概率大小差不多，这时候我们可能需要去联系上下文，所以需要联系language model
![[Pasted image 20241201211510.png]]
可以看到我们要找的词只跟前一个词和后一个词有关系，所以只用做这两个条件概率，然后做乘积

>真题
> ![[Pasted image 20241201212204.png]]
> ![[Pasted image 20241201212220.png]]
> 最后答案要log，是-6.几    -6.121044127019474

### Solving real world spelling errors
![[Pasted image 20241201213137.png]]
因为有可能是word本身可能也是正确的词，不能一下看出来是正确的，所以需要将这个词本身也加入到Candidate set中

Noisy channel for real-word spel correction
![[Pasted image 20241201213315.png]]
![[Pasted image 20241201213426.png]]
对所有可能的词进行两两组合并计算概率，最大的那个就是正确的
>真题
>![[Pasted image 20241201213613.png]]


那我们要怎么去得到这些概率呢？依旧是Language model和Channel model
![[Pasted image 20241201231238.png]]

isolated word correction孤立词校正仅考虑单词本身（无上下文依赖）
编辑距离（levenshtein distance)
N gram overlap
>![[Pasted image 20241201234510.png]]Sample: 2次

weighted edit distance
![[Pasted image 20241201234637.png]]

N gram overlap
![[Pasted image 20241201234711.png]]
计算重叠部分
![[Pasted image 20241201234751.png]]

Jarccard系数 = 交集/并集
可以设置一个threshold去判断这两个值是否相似

![[Pasted image 20241202005559.png]]

以上都是单个单词的候选词相似性
如果需要结合上下文的话，就需要语言模型：
每次fixed固定一个word，然后得到所有其他的词的可能的形式，得到最大概率的短语就是最符合情况的

## Part3 Soundex

code有过程分
- 如何构建数据结构，
- string大小写替换，replace，startwith，endwith
- 读取输入：cmd命令行，  sys.argv[1] ; 用户输入 sys.stdin.readlines  或者 input( )
- 读取文件 with open file
- math中的log 指数计算
- 用os去构建path

soundex是通过语义语音来recursion
广泛应用在人名上
A.typical algorithm
把一个term转换为一个4位的编码code，如果发音相似则code相似
![[Pasted image 20241202012936.png]]
- 取首字母 sys.arv[1]  然后 str[0]
- 遍历word剩下的字母，转换位digit  。用for 或者while；给出的规则其实是一个dictionary字典类型（在遍历之前全部变大写或者小写word.upper()或者word.lower()， 
- 去重（第四步），在digit基础上前后比较
- 去掉0
- 取出4位digit： 如果不足4位则补0，超过则取前四个
![[Pasted image 20241202013907.png]]
【去年考Language model， 如何实现bigram】

## Part4 Index Construction
![[Pasted image 20241202014351.png]]
memory: 速度快，但是空间小
disk:速度慢，但空间大

a）RCV1
![[Pasted image 20241202014720.png]]
N是document数量，L是每个doc中平均token数量，M是经过去重 归一化的terms
倒数第二行平均长度变高是因为经过去重归一化之后terms总数变少了

构建过程
 ![[Pasted image 20241202020013.png]]
 首先对term docID关系的记录
 ![[Pasted image 20241202020112.png]]
 根据term进行排序

一些其他的形式
hash的速度快
![[Pasted image 20241202020428.png]]
不会有计算
![[Pasted image 20241202020530.png]]
归块儿化处理（局部有序）
处理过之后合并到一个大的里面
![[Pasted image 20241202021013.png]]
cons：有很多中间文件，且memory一定要够，但是确实是比较快的

![[Pasted image 20241202021116.png]]
空间不够的话用这个

如果document有变化：
![[Pasted image 20241202021244.png]]


![[Pasted image 20241202021938.png]]
合并，直到它没有同类项

![[Pasted image 20241202022227.png]]
位运算：初始状态disk和memory中
>![[Pasted image 20241202022312.png]]
>真题
>0101+0001=0110

















 







