
***
# C中全局变量与静态变量的使用探究-R.U.Airil-2018.11.5
## 全局变量部分
### 2018.12.08更新
下面用【删除】【删除】包围并斜体标注的部分是错的。
无论是在什么地方，只要写了extern，就只会是声明。要使用全局变量，正确的方式是在main前面按照通常方式定义，然后在用到的函数或者文件里用extern int 声明（定义处的文件例外，可以直接用。）
***
今天做作业有一道例题是联系外部变量的定义与声明，出于个人的强迫症，我把sub1,sub2两个函数都移到了main的前面，然后忽视了最后一句的`int exvar；`，由此引出了一系列有意思的问题。
***
首先要说明的一点是，任何时候，对同一个变量定义两次都会报错，所以不要干这种事。
先来看两条语句
```C 
extern int i;
int i;
```
这两句话的区别在哪里呢？
前者必定是个变量声明(后面有一个<a href = "#specialeg">`特例`</a>)，后者则既可能是个声明，也可能是个定义，这就要看下面的解释了。
首先可以肯定，单独的写一句
```C
extern int i;
```
肯定是会报错的————变量i并没有被定义。而且我们还会发现，只要你写过这句话，你在main里再写
```C
int i;
```
只会被视作是声明而非定义，因此依然会报错，比如这样：
```C
#include ...
...
int main(){
    extern int exvar;
    int exvar;
    exvar = 0;
    printf("%d\n", exvar);
}
```
会报错。
![](https://raw.githubusercontent.com/R-U-Airil/C-Language-Learning/master/TIM%E6%88%AA%E5%9B%BE20181106001710.jpg)

即便你写成
```C
#include ...
...
int main(){
    extern int exvar;
    int exvar = 0;
    printf("%d\n", exvar);
}
```
或者
```C
#include ...
...
int main(){
    extern int exvar = 0;
    printf("%d\n", exvar);
}
```
也是会报错的。第一种是因为`int exvar = 0;`这是个局部变量定义，和前面的声明矛盾：
![](https://raw.githubusercontent.com/R-U-Airil/C-Language-Learning/master/TIM%E6%88%AA%E5%9B%BE20181106004220.jpg)

第二种，会提示你用extern声明的同时不能定义此变量，这也是extern的另一性质。
![](https://raw.githubusercontent.com/R-U-Airil/C-Language-Learning/master/TIM%E6%88%AA%E5%9B%BE20181106004311.jpg)

**正确的方式是什么？** 把`int exvar;`语句写在main的前面，这种情况下不在main里声明也没关系， 【删除】*因为这样定义的变量默认带有extern标记（？）*【删除】 并且自动初始化为0。 【删除】*或者是在main中用extern声明后在main结束之后补上一句`int exvar;`作为定义（当然愿意初始化也行，不初始化则默认初始化为0）。*【删除】

【删除】<a id = "specialeg"> </a> *不过也有能满足我的强迫症——main一定要在最后面——的方法* 

*如果我们写*
```C
#include ...
...

extern int exvar;

int main(){
    printf("%d\n", exvar);
}
```
*这种情况下exvar又成了已定义变量，和上面的在main内写`extern int exvar = 0;`报错的情况矛盾，然而它就是这么编译……*【删除】

但是如果main中不声明，只在main后面写了`extern int x;`或者`int x;`，它们还是只会被认为是声明，并且如果这种情况下再初始化它们，错误只会更加严重。

**所以在所有函数前面把全局变量的定义写好才是正道啊233**

## 2018.11.9 补充
此前好奇了一下在main的前面，普通的`int x;`和特别注明的`Extern int x;`有什么区别（我之前的猜测是第一种定义法没法用在多文件里）
然后就写了一份代码：
```C
//mainExtern.c
#include<stdio.h>

int x;
extern int y;

void func(void);

int main(int argc, char const* argv[]){
     extern int z;
     z = 3;
     func();
     return 0;
}
//funcExtern.c
#include<stdio.h>

void func(void){
       printf(“%d %d %d”, x, y, z);
}
```
然后会报funcExtern.c中x, y, z未定义。
## 静态变量
代码如下

```C
//mainStatic.c
#include<stdio.h>

void func(int t){
    static int x = 1;
    printf("Defined: x = %d\n", x);
    static int y = 2;
    printf("Time %d: y = %d", t, y);
    ++y;
}
//funcStatic.c
#include<stdio.h>

void func(int t){
    static int x = 1;
    printf("Defined: x = %d\n", x);
    static int y = 2;
    printf("Time %d: y = %d", t, y);
    ++y;
}
```
输出结果：

```
Defined: x = 1;
Time 0: y = 2;
Defined: x = 1;
Time 1: y = 3;
Main: x = 0;
```
可见
1. static关键字并不能阻止一个变量名不被再使用，这种情况只会创建两个独立的变量（我猜区分它们的名字的方式和区分不同函数中的同名局部变量的方式相同）
2. 静态变量的回收确实是在程序结束之后才进行的。离开某个源文件对应的函数并不会导致回收（思考一下也应该是这样，毕竟可执行文件只有一个）