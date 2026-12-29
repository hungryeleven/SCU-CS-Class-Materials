# C 语言程序设计基础 · 期末题库

按拍摄顺序分为 A、B 两卷。部分照片题号出框，依据相邻题号推定。104 张照片各对应一道，另有 4 道补编。标题、断行、缩进、填空线及操作提示统一整理。↙ 表示回车。代码保留原考点，包括故意写错的语句和旧式 C 写法。

## A 卷

### A01　单选　照片题

在 C 语言中，char 类型数据在内存中存储的是（ ）。

A. `补码`

B. `反码`

C. `原码`

D. `ASCII码`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

按题库的 ASCII 环境，字符以字符编码值存储。补码描述有符号整数的表示方式，ASCII 则规定字符与数值的对应。C 标准允许使用其他执行字符集。

</details>

### A02　单选　照片题

下面程序的输出是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int x=10,y=3;
    printf("%d\n",y=x/y);
}
```

A. `0`

B. `1`

C. `3`

D. `不确定的值`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

两个操作数都是 int，10/3 向零截断得 3。赋值表达式 y=x/y 的值也是 3，随后用 %d 输出。

**GCC 实测**

输出

```text
3
```

</details>

### A03　单选　照片题

以下程序的输出结果是\_\_\_\_。

```c
main()
{
    int a=6,b=4,c=5,d;
    printf("%d\n",d=a>c?(a>c?a:c):(b));
}
```

A. `5`

B. `4`

C. `6`

D. `不确定`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

a>c 为真，选择第一个分支。该分支再次比较 a>c，得到 a=6，赋给 d 后输出。

**GCC 实测**

输出

```text
6
```

</details>

### A04　单选　照片题

有以下程序，执行后输出的结果是\_\_\_\_。

```c
main()
{
    int i=10,j=1;
    printf("%d,%d\n",i--,++j);
}
```

A. `9,2`

B. `10,2`

C. `9,1`

D. `10,1`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

i-- 的表达式值为旧值 10，++j 的值为增量后的 2。两个实参修改不同变量，求值次序不改变结果。

**GCC 实测**

输出

```text
10,2
```

</details>

### A05　单选　照片题

如下程序中的 for 循环执行的次数是\_\_\_\_。

```c
#define N 2
#define M N+1
#define NUM 2*M+1
main()
{
    int i;
    for(i=1;i<=NUM;i++) printf("%d\n",i);
}
```

A. `5`

B. `6`

C. `7`

D. `8`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

预处理后上界是 2*2+1+1=6。i 从 1 到 6，含两端，共执行 6 次。

**GCC 实测**

输出

```text
1
2
3
4
5
6
```

</details>

### A06　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
long fib(int n)
{
    if(n>2) return(fib(n-1)+fib(n-2));
    else return(2);
}
main()
{
    printf("%ld\n",fib(3));
}
```

A. `2`

B. `4`

C. `6`

D. `8`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

fib(3) 调用 fib(2) 和 fib(1)，二者均返回 2，和为 4。

**GCC 实测**

输出

```text
4
```

</details>

### A07　单选　照片题

以下程序的结果是\_\_\_\_。

```c
int a,b;
void fun()
{
    a=100; b=200;
}
main()
{
    int a=5,b=7;
    fun();
    printf("%d%d\n",a,b);
}
```

A. `100200`

B. `57`

C. `200100`

D. `75`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

fun 修改的是全局变量。main 的局部 a、b 遮蔽同名全局变量，两个 %d 紧邻，输出 57。

**GCC 实测**

输出

```text
57
```

</details>

### A08　单选　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
float fun(int x,int y)
{
    return(x+y);
}
main()
{
    int a=2,b=5,c=8;
    printf("%3.0f\n",fun((int)fun(a+c,b),a-c));
}
```

A. `编译出错`

B. `9`

C. `21`

D. `9.0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

内层 fun(10,5) 返回 15，转为 int 后与 -6 相加得 9。%3.0f 产生宽度 3、无小数位的输出，9 前有两个空格。

**GCC 实测**

输出

```text
  9
```

</details>

### A09　单选　照片题

以下叙述中正确的是\_\_\_\_。

A. `局部变量说明为static存储类，其生存期将得到延长`

B. `全局变量说明为static存储类，其作用域将被扩大`

C. `任何存储类的变量在未赋初值时，其值都是不确定的`

D. `形参可以使用的存储类说明符与局部变量完全相同`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

局部 static 对象具有静态存储期，其名字仍是块作用域。文件作用域加 static 会限制链接范围，且静态存储期对象默认零初始化。

</details>

### A10　单选　含补写

以下程序运行后的输出结果是\_\_\_\_。

```c
void f(int b[])
{
    int i;
    for(i=2;i<6;i++) b[i]*=2;
}
main()
{
    int a[10]={1,2,3,4,5,6,7,8,9,10},i;
    f(a);
    for(i=0;i<10;i++) printf("%d,",a[i]);
}
```

A. `1,2,3,4,5,6,7,8,9,10,`

B. `1,2,6,8,10,12,7,8,9,10,`

C. `1,2,3,4,10,12,14,16,9,10,`

D. `2,4,6,8,10,12,14,16,18,20,`

> 补写：照片下缘止于 C 项，D 项为新增干扰项。图中 b[i]* =2 的星号与等号间有空隙，练习版按复合赋值 *= 排版。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

循环修改下标 2 至 5，对应 3、4、5、6，翻倍后为 6、8、10、12。其余元素不变，每个元素后仍有逗号。

**GCC 实测**

输出

```text
1,2,6,8,10,12,7,8,9,10,
```

</details>

### A11　单选　照片题

以下叙述中正确的是\_\_\_\_。

A. `C语言中的文件是流式文件，因此只能顺序存取数据`

B. `打开一个已存在的文件并进行了写操作后，原有文件中的全部数据必定被覆盖`

C. `在一个程序中当对文件进行了写操作后，必须先关闭该文件然后再打开，才能读到第1个数据`

D. `当对文件的读（写）操作完成之后，必须将它关闭，否则可能导致数据丢失`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

关闭输出流会尝试刷新缓冲区。文件可定位，写入是否覆盖取决于打开模式，读写切换在满足标准条件时也可通过定位等操作完成。

</details>

### A12　单选　照片题

若 fp 是指向某文件的指针，且已读到文件末尾，则库函数 feof(fp) 的返回值是\_\_\_\_。

A. `EOF`

B. `-1`

C. `非零值`

D. `NULL`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

feof 检测 EOF 指示器，置位时返回非零值。它通常在读操作尝试越过末尾后置位，仅位于末尾并不足以保证已置位。

</details>

### A13　单选　照片题

下列关于 C 语言数据文件的叙述中正确的是\_\_\_\_。

A. `文件由ASCII码字符序列组成，C语言只能读写文本文件`

B. `文件由二进制数据序列组成，C语言只能读写二进制文件`

C. `文件由记录序列组成，可按数据的存放形式分为二进制文件和文本文件`

D. `文件由数据流形式组成，可按数据的存放形式分为二进制文件和文本文件`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

标准 I/O 将文件作为流处理，分为文本流和二进制流。C 支持两者，文件内容也不必组织为定长记录。

</details>

### A14　单选　照片题

以下叙述中错误的是\_\_\_\_。

A. `C程序中的#include和#define行均不是C语句`

B. `在C语言常用运算符中，赋值运算符的优先级非常低，仅高于逗号运算符`

C. `C程序中，j++ 是一个自增表达式，其运算结果会使变量的值加1`

D. `C程序中，+、-、*、/、%号是算术运算符，可用于整型和实型数的运算`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

% 两个操作数必须是整数类型。预处理指令不属于 C 语句，j++ 会令 j 加一，赋值运算符优先级高于逗号。

</details>

### A15　单选　照片题

算法中，对需要执行的每一步操作，必须给出清楚、严格的规定。这属于算法的\_\_\_\_。

A. `正当性`

B. `可行性`

C. `确定性`

D. `有穷性`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

“每一步均有清楚、严格的规定”描述确定性。有穷性要求步骤有限，可行性要求操作能够执行。

</details>

### A16　单选　照片题

程序运行后的输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int a=0,b=0;
    a=10; /*给a赋值*/
    b=20; /*给b赋值*/
    printf("a+b=%d\n",a+b); /*输出计算结果*/
}
```

A. `a+b=10`

B. `a+b=30`

C. `30`

D. `出错`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

a+b=30，格式字符串还包含字面量 a+b=，故打印 a+b=30 后换行。

**GCC 实测**

输出

```text
a+b=30
```

</details>

### A17　单选　照片题

C 语言中用于结构化程序设计的三种基本结构是\_\_\_\_。

A. `顺序结构、选择结构、循环结构`

B. `if、switch、break`

C. `for、while、do-while`

D. `if、for、continue`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

结构化程序设计的三种基本控制结构为顺序、选择与循环，其余选项列举的是语句或关键字。

</details>

### A18　单选　照片题

有以下程序，程序输出\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int a=0,b=0,c=0,d=0;
    if(a=1) b=1;c=2;
    else d=3;
    printf("%d,%d,%d,%d\n",a,b,c,d);
}
```

A. `0,1,2,0`

B. `0,0,0,3`

C. `1,1,2,0`

D. `编译有错`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

if 的子语句只有 b=1;。c=2; 将 if 与 else 隔开，导致 else 无法配对，编译失败。

**GCC 实测**

编译失败，else 没有对应的 if。

</details>

### A19　单选　照片题

有以下程序，执行后输出的结果是\_\_\_\_。

```c
main()
{
    int a=5,b=4,c=3,d=2;
    if(a>b>c)
        printf("%d\n",d);
    else if((c-1>=d)==1)
        printf("%d\n",d+1);
    else
        printf("%d\n",d+2);
}
```

A. `2`

B. `3`

C. `4`

D. `编译时有错，无结果`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

a>b>c 解析为 (a>b)>c，即 1>3，为假。c-1>=d 成立，与 1 相等，输出 d+1=3。

**GCC 实测**

输出

```text
3
```

</details>

### A20　单选　照片题

阅读以下程序。程序运行后，如果从键盘上输入 5，则输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int x;
    scanf("%d",&x);
    if(x--<5) printf("%d\n",x);
    else printf("%d\n",x++);
}
```

A. `3`

B. `4`

C. `5`

D. `6`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

比较使用 x-- 的旧值 5，条件假，但 x 已减到 4。else 中 x++ 先提供 4 给 printf，再递增。

**GCC 实测**

输入

```text
5
```

输出

```text
4
```

</details>

### A21　单选　照片题

若有说明语句 double *p,a; 则能通过 scanf 语句正确给输入项读入数据的程序段是\_\_\_\_。

A. `*p=&a; scanf("%lf",p);`

B. `*p=&a; scanf("%f",p);`

C. `p=&a; scanf("%lf",*p);`

D. `p=&a; scanf("%lf",p);`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

p=&a 令 p 指向 double 对象，scanf 的 %lf 需要 double *。*p 是对象值，不能充当所需指针。

</details>

### A22　单选　照片题

若有一些定义和语句，则以下选项中错误的语句是\_\_\_\_。

```c
#include <stdio.h>
int a=4,b=3,*p,*q,*w;
p=&a; q=&b; w=q; q=NULL;
```

A. `*p=0;`

B. `w=p;`

C. `*p=va;`

D. `*p=*w;`

> C 项图中读作 va，保留原貌。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

va 在已给代码中未声明。w=q 已复制地址，之后置空 q 并不会改变 w，因此 *p=*w 仍有效。

</details>

### A23　单选　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
main()
{
    int a=1,b;
    for(b=1;b<=10;b++)
    {
        if(a>=8) break;
        if(a%2==1){a+=5;continue;}
        a-=3;
    }
    printf("%d\n",b);
}
```

A. `3`

B. `4`

C. `5`

D. `6`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

前三轮开始时 a 分别为 1、6、3，执行后分别为 6、3、8。第四轮触发 break，b 为 4。

**GCC 实测**

输出

```text
4
```

</details>

### A24　单选　照片题

以下叙述中正确的是\_\_\_\_。

A. `break语句只能用于switch语句体中`

B. `continue语句的作用是：使程序的执行流程跳出包含它的所有循环`

C. `break语句只能用在循环体内和switch语句体中`

D. `在循环内使用break语句和continue语句的作用相同`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

break 退出直接包含它的最内层循环或 switch。continue 跳到循环的下一轮控制步骤，不退出所有循环。

</details>

### A25　单选　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
main()
{
    int k=4,n=0;
    for(;n<k;)
    {
        n++;
        if(n%3!=0) continue;
        k--;
    }
    printf("%d,%d\n",k,n);
}
```

A. `1,1`

B. `2,2`

C. `3,3`

D. `4,4`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

n 加到 3 时首次满足 n%3==0，k 减到 3。随后 n<k 为假，打印 3,3。

**GCC 实测**

输出

```text
3,3
```

</details>

### A26　单选　照片题

以下不构成无限循环的语句或语句组是\_\_\_\_。

A. `n=0; do{++n;} while(n<=0);`

B. `n=0; while(1){n++;}`

C. `n=10; while(n);{n--;}`

D. `for(n=0,i=1; ;i++) n+=i;`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

do 循环先令 n 由 0 变 1，条件失败。C 项 while 后的分号构成空循环体，后面的 n-- 无法执行。B、D 按题库控制流理解，若发生有符号溢出则实际行为未定义。

</details>

### A27　单选　照片题

已知 int x=12,y=3; 执行下述程序后，变量 x 的值是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int x=12,y=3;
    do
    {
        x/=y--;
    }while(x>y);
    printf("%d\n",x);
}
```

A. `1`

B. `2`

C. `3`

D. `程序运行有错误`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

先用旧 y=3、2、1 作除数，x 依次变为 4、2、2，y 变为 2、1、0。此时 x>y 仍成立，下一轮整数除以零，行为未定义。

</details>

### A28　单选　照片题

在以下给出的表达式中，与 while(E) 中的 (E) 不等价的表达式是\_\_\_\_。

A. `(!E==0)`

B. `(E>0||E<0)`

C. `(E==0)`

D. `(E!=0)`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

while 在 E 非零时进入循环，E==0 则相反。按题库的普通整数表达式理解，其他选项的真假与 E 相同。

</details>

### A29　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
main()
{
    int n[5]={0,0,0},i,k=2;
    for(i=0;i<k;i++) n[i]=n[i]+1;
    printf("%d\n",n[k]);
}
```

A. `不确定的值`

B. `2`

C. `1`

D. `0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

只增加 n[0] 和 n[1]，k 保持 2，n[2] 的初始化值为 0。

**GCC 实测**

输出

```text
0
```

</details>

### A30　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
main()
{
    int a[3][3]={{1,2},{3,4},{5,6}},i,j,s=0;
    for(i=1;i<3;i++)
        for(j=0;j<=i;j++)
            s+=a[i][j];
    printf("%d\n",s);
}
```

A. `18`

B. `19`

C. `20`

D. `21`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

处理第 1、2 行，分别累加 3+4 与 5+6+0，总和 18，缺省初始化的元素为 0。

**GCC 实测**

输出

```text
18
```

</details>

### A31　单选　照片题

以下程序的输出结果是\_\_\_\_。

```c
main()
{
    int b[3][3]={0,1,2,0,1,2,0,1,2},i,j,t=1;
    for(i=0;i<3;i++)
        for(j=i;j<=i;j++) t=t+b[i][b[j][j]];
    printf("%d\n",t);
}
```

A. `3`

B. `4`

C. `1`

D. `9`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

内层每次只执行 j=i。b[j][j] 依次为 0、1、2，外层取值同为 0、1、2，连同初始值 1 得 4。

**GCC 实测**

输出

```text
4
```

</details>

### A32　单选　照片题

有定义语句 char s[10]; 若要从终端给 s 输入 5 个字符，错误的输入语句是\_\_\_\_。

A. `gets(&s[0]);`

B. `scanf("%s",s+1);`

C. `gets(s);`

D. `scanf("%s",s[1]);`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

s[1] 是 char 值，%s 需要可写字符缓冲区的地址。s+1 是合法地址，但读取内容从第二个位置开始。gets 在现代 C 中已移除。

</details>

### A33　单选　补编练习

以下程序的输出结果是\_\_\_\_。

```c
#include <stdio.h>
int main(void)
{
    char s[]="ab\0cd";
    printf("%d",(int)sizeof s);
    return 0;
}
```

A. `2`

B. `4`

C. `5`

D. `6`

> 缺少整题照片。此题为独立编写的同类练习，原题内容未知。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

数组包含 a、b、显式空字符、c、d，以及隐式的末尾空字符，共 6 字节。sizeof 统计整个数组。

**GCC 实测**

输出

```text
6
```

</details>

### A34　单选　补编练习

已知 char s[]="abcdef"; 则表达式 *(s+2) 的值为\_\_\_\_。

A. `'a'`

B. `'b'`

C. `'c'`

D. `'d'`

> 缺少整题照片。此题为独立编写的同类练习，原题内容未知。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

s+2 指向下标 2，解引用为第三个字符 'c'。

</details>

### A35　单选　照片题

以下选项中合法的字符常量是\_\_\_\_。

A. `"B"`

B. `'\010'`

C. `68`

D. `D`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

'\010' 是用八进制转义表示的单个字符常量。双引号表示字符串，68 是整数常量，D 是标识符。

</details>

### A36　单选　照片题

有以下程序，执行后的输出结果是\_\_\_\_。

```c
main()
{
    int a=1,b=3,c=5;
    int *p1=&a,*p2=&b,*p=&c;
    *p=*p1*(*p2);
    printf("%d\n",c);
}
```

A. `1`

B. `2`

C. `3`

D. `4`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

p 指向 c，*p1 为 1，*p2 为 3，相乘后通过 *p 写回 c。

**GCC 实测**

输出

```text
3
```

</details>

### A37　单选　照片题

以下程序的运行结果是\_\_\_\_。

```c
#include <stdio.h>
void fun(char *t,char *s)
{
    while(*t!=0) t++;
    while((*t++=*s++)!=0);
}
main()
{
    char ss[10]="acc",aa[10]="bbxxyy";
    fun(ss,aa); printf("%s,%s\n",ss,aa);
}
```

A. `accxyy,bbxxyy`

B. `acc,bbxxyy`

C. `accxxyy,bbxxyy`

D. `accbbxxyy,bbxxyy`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

先走到 ss 的结束符，再逐字节复制 aa，包括末尾空字符。ss 成为 accbbxxyy，aa 保持 bbxxyy，两串以逗号隔开。

**GCC 实测**

输出

```text
accbbxxyy,bbxxyy
```

</details>

### A38　单选　照片题

有定义语句 int x,y; 若要通过 scanf("%d,%d",&x,&y); 语句使变量 x 得到数值 11，变量 y 得到数值 12，下面四组输入形式中，错误的是\_\_\_\_。

A. `11 12↙`

B. `11,12↙`

C. `11, 12↙`

D. `11,↙12↙`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

格式中的逗号必须在输入中匹配。第二个 %d 可跳过逗号后的空格或换行，A 缺少逗号，转换只能完成第一项。

</details>

### A39　单选　照片题

已知 i、j、k 为 int 型变量，若从键盘输入 1,2,3↙，使 i 的值为 1、j 的值为 2、k 的值为 3，以下选项中正确的输入语句是\_\_\_\_。

A. `scanf("%2d%2d%2d",&i,&j,&k);`

B. `scanf(""%d %d %d",&i,&j,&k);`

C. `scanf("%d,%d,%d",&i,&j,&k);`

D. `scanf("i=%d,j=%d,k=%d",&i,&j,&k);`

> B 项格式串开头可见两个双引号，按图保留。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

输入用字面逗号分隔，应在格式中逐个匹配。字段宽度限制读取长度，不能让 %d 跳过逗号。

</details>

### A40　单选　照片题

设有定义 int a; float b; 执行 scanf("%2d%f",&a,&b); 语句时，若从键盘输入 8876 543.0〈回车〉，a 和 b 的值分别是\_\_\_\_。

A. `886和543.000000`

B. `88和76.000000`

C. `88和543.000000`

D. `76和543.000000`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

%2d 只消耗 88，余下的 76 紧接着由 %f 读取。543.0 仍留在输入流中。

</details>

### A41　填空　照片题

函数 fun 的功能是计算 x^n。主函数中已经正确定义 m、a、b 变量并赋值，并调用 fun 函数计算 m=a^4+b^4-(a+b)^3。实现这一计算的函数调用语句为 m=\_\_\_\_。

```c
double fun(double x,int n)
{
    int i; double y=1;
    for(i=1;i<=n;i++) y=y*x;
    return y;
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
fun(a,4)+fun(b,4)-fun(a+b,3)
```

fun 将 y 从 1 起连续乘 x 共 n 次。三个调用分别对应两个四次方和一个三次方，按题意相加再相减。

**GCC 实测**

输出

```text
-6
```

</details>

### A42　填空　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
main()
{
    char a[]="Language",b[]="Programe";
    char *p1,*p2; int k;
    p1=a; p2=b;
    for(k=0;k<=7;k++)
        if(*(p1+k)==*(p2+k)) printf("%c",*(p1+k));
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
gae
```

同下标比较两个字符串，在下标 3、5、7 分别匹配 g、a、e。%c 没有分隔符，直接拼成 gae。

**GCC 实测**

输出

```text
gae
```

</details>

### A43　填空　照片题

设有如下宏定义，以下程序段通过宏调用实现变量 a、b 内容的交换，请填空。

```c
#define MYSWAP(z,x,y) {z=x; x=y; y=z;}
float a=5,b=16,c;
MYSWAP(____,a,b);
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
c
```

展开为 {c=a; a=b; b=c;}。c 保存 a 的旧值，使最后一步仍能恢复到 b。

**GCC 实测**

输出

```text
16 5
```

</details>

### A44　填空　照片题

在对文件进行操作的过程中，若要求文件的位置回到文件的开头，应当调用的函数是\_\_\_\_。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
rewind(fp)
```

rewind 将文件位置设回开头，并清除流的错误和 EOF 指示器。若只要求定位，成功的 fseek(fp,0L,SEEK_SET) 也可回到开头。

</details>

### A45　填空　照片题

给定 “a” 的 ASCII 码为 97，以下程序的输出结果是（ ）。

```c
#include <stdio.h>
void main()
{
    int m,n;
    m='m'+3-2;
    n='M'+'3'-'2';
    printf("%c,%d",n,m);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
N,110
```

'm' 的 ASCII 值为 109，整数加减后为 110。'3'-'2'=1，所以 n 为 'N'。%c 先打印 N，%d 后打印 110。

**GCC 实测**

输出

```text
N,110
```

</details>

### A46　填空　含补写

以下程序的输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int a=10,b=20,m=0;
    switch(a%3)
    {
        case 0: m++;break;
        case 1: m++;
            switch(b%2)
            {
                case 0:m++;break;
                default:m++;
            }
    }
    printf("%d\n",m);
}
```

> 首行被网页标题遮挡，问法按可见程序补述。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
2
```

10%3=1，进入外层 case 1 自增一次。20%2=0，进入内层 case 0 再自增，break 退出内层 switch。

**GCC 实测**

输出

```text
2
```

</details>

### A47　填空　照片题

已知字符 A 的 ASCII 码值为 65，以下语句的输出结果是\_\_\_\_。

```c
char ch='B';
printf("%c %d\n",ch,ch);
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B 66
```

字符 'B' 的 ASCII 值为 66。%c 输出字符，%d 输出提升后的整数，中间保留一个空格。

**GCC 实测**

输出

```text
B 66
```

</details>

### A48　填空　照片题

填写程序中的空白处。

```c
main()
{
    int a,n,count=1;
    long sn=0,tn=0;
    printf("please input a and n:\n");
    scanf("%d%d",&a,&n);
    printf("a=%d,n=%d\n",a,n);
    while(count<=n)
    {
        tn+=a;
        sn+=tn;
        tn*=____;
        count++;
    }
    printf("a+aa+...=%ld\n",sn);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
10
```

每轮先给当前项加 a，再将其累加到 sn。乘 10 左移一位，使下一轮再加 a 时形成 aa、aaa 等项。此写法按十进制单个数字 a 理解。

**GCC 实测**

输入

```text
2 3
```

输出

```text
please input a and n:
a=2,n=3
a+aa+...=246
```

</details>

### A49　填空　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
main()
{
    int i,n[]={0,0,0,0,0};
    for(i=1;i<=4;i++)
    {
        n[i]=n[i-1]*2+1;
        printf("%d ",n[i]);
    }
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
1 3 7 15
```

n[0]=0，每一步取前一项的两倍再加 1。每个数后均输出一个空格。

**GCC 实测**

输出

```text
1 3 7 15 
```

</details>

### A50　填空　照片题

在 C 语言中，double 型数据占用\_\_\_\_个字节。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
8（题库环境）
```

常见 IEEE 754 binary64 实现中 sizeof(double) 为 8。C 标准不规定 double 必须占 8 字节，实际值用 sizeof(double) 查询。

</details>

### A51　上机　补编练习

补全函数 fun，统计字符串中连续出现的数字段数。例如输入 ab12c003d，返回 2。空串返回 0。不得修改输入字符串。

```c
int fun(const char *s)
{
    int n=0,prev=0;
    while(*s){
        int digit=(*s>='0' && *s<='9');
        if(____) n++;
        prev=____;
        s++;
    }
    return n;
}
```

> 缺少整题照片。此题为独立编写的同类练习，原题内容未知。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
digit && !prev；digit
```

当前是数字且上一字符不是数字时，刚进入一个新数字段。更新 prev 后继续，连续数字只计一次。

**GCC 实测**

输出

```text
2 0 3
```

</details>

### A52　上机　照片题

modi29.c｜函数 fun 的功能是求出两个非零正整数的最大公约数，并作为函数值返回。例如，给 num1 和 num2 分别输入 49 和 21，输出 7；分别输入 27 和 81，输出 27。请改正程序中的错误，使它能得出正确结果。不要改动 main 函数，不得增行或删行，也不得更改程序的结构。

```c
#include <stdio.h>
int fun(int a,int b)
{int r,t;
 if(a<b)
 {t=b;b=a;a=t;}
 r=a%b;
 while(r!=0)
 {a=b;b=r;r=a%b;}
/*************found************/
 return(a);
}
main()
{int num1,num2,a;
 printf("Input num1 num2:  ");scanf("%d%d",&num1,&num2);
 printf("num1=%d  num2=%d\n\n",num1,num2);
 a=fun(num1,num2);
 printf("The maximum common divisor is %d\n\n",a);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
return(b);
```

辗转相除法保持 gcd(a,b)=gcd(b,a%b)。余数变为 0 时，当前 b 就是最大公约数。49 与 21 得 7，27 与 81 得 27。

**GCC 实测**

输入

```text
49 21
```

输出

```text
Input num1 num2:  num1=49  num2=21

The maximum common divisor is 7
```

</details>

### A53　上机　含补写

modi43.c｜函数 fun 的功能是给定 n 个实数，输出平均值，并统计在平均值以上（含平均值）的实数个数。例如 n=8 时输入 193.199、195.673、195.757、196.051、196.092、196.596、196.579、196.763，所得平均值为 195.838745，在平均值以上的实数个数应为 5。请改正程序中的错误。不要改动 main 函数，不得增行或删行，也不得更改程序的结构。

```c
#include <conio.h>
#include <stdio.h>
#include <stdlib.h>
int fun(float x[],int n)
/*************found************/
  int j,c=0;float xa=0.0;
    for(j=0;j<n;j++)
      xa+=x[j]/n;
    printf("ave=%f\n",xa);
    for(j=0;j<n;j++)
/*************found************/
      if(x[j]=>xa)
        c++;
    return c;
}

main()
{float x[100]={193.199,195.673,195.757,196.051,196.092,196.596,196.579,196.763};
 system("cls");
 printf("%d\n",fun(x,8));
}
```

> 第 18 行末被题窗挡住，按右侧样例补入 196.763};。函数开头缺左花括号、比较符写作 => 均照图保留。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
函数头后的 found 行补 {；把 => 改成 >=
```

先逐项累加 x[j]/n 得平均值，再计数大于等于平均值的元素。注意不要改变原比较所要求的含平均值条件。

**GCC 实测**

输出

```text
ave=195.838745
5
```

</details>

### A54　上机　含补写

prog8.c｜检查输入的一行中有无相邻两字符相同。在程序的下划线处填入正确的内容，使程序得出正确的结果，请勿删除 found 标记。

```c
#include<stdio.h>

main()
{
    char a,b;
    printf("input a string:\n");

    /**********found**********/
    b=____();
    /**********found**********/
    while((a=____())!='\n')
    {
        /**********found**********/
        if(a____b)
        {
            printf("same character\n");
            break;
        }
        /**********found**********/
        b=____;
    }
}
```

> 右侧题干末尾出框，按可见文字及代码概述。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
getchar；getchar；==；a
```

先读上一字符 b，再逐个读 a，遇换行结束。a==b 则报告，否则 b=a 为下一轮保存上一字符。实际健壮实现应以 int 存储 getchar 返回值并检查 EOF。

**GCC 实测**

输入

```text
abb
```

输出

```text
input a string:
same character
```

</details>


## B 卷

### B01　单选　照片题

以下有 4 组用户标识符，其中合法的一组是\_\_\_\_。

A. `FOR  -sub  Case`

B. `4d  DO  Size`

C. `f2_G3  IF  abc`

D. `WORD  void  define`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

标识符可包含字母、数字、下划线，不能以数字开头，也不能是关键字。IF 与小写 if 不同。A 有 -sub，B 有 4d，D 有 void。

</details>

### B02　单选　照片题

有如下程序段，执行该程序段后，x 的值为\_\_\_\_。

```c
int a=14,b=15,x;
char c='A';
x=(a && b) && (c<'B');
```

A. `true`

B. `false`

C. `0`

D. `1`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

a、b 都非零，a&&b 为 1。题设字符集下 'A'<'B' 成立，逻辑与结果为整数 1。

**GCC 实测**

输出

```text
1
```

</details>

### B03　单选　照片题

设 x、y、t 均为 int 型变量，则执行下列语句后，y 的值为\_\_\_\_。

```c
x=y=3;t=++x||++y;
```

A. `不定值`

B. `4`

C. `3`

D. `1`

> 运算符有重影，按逻辑或 || 录入。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

由 x=y=3 开始，++x 得 4，逻辑或短路，不求值 ++y，故 y 保持 3。此结论依据校注中的 || 转录。

</details>

### B04　单选　照片题

设变量已正确定义并赋值，以下正确的表达式是\_\_\_\_。

A. `x=y*5=x+z`

B. `int(15.8%5)`

C. `x=y+z+5,++y`

D. `x=25%5.0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

x=y+z+5,++y 是逗号表达式，先赋值再递增。A 尝试给乘法结果赋值，B 的转换语法与取余操作数均有问题，D 对浮点数取余。

</details>

### B05　单选　照片题

以下叙述中正确的是\_\_\_\_。

A. `预处理命令行必须位于C源程序的起始位置`

B. `在C语言中，预处理命令行都以“#”开头`

C. `每个C程序必须在开头包含预处理命令行：#include<stdio.h>`

D. `C语言的预处理不能实现宏定义和条件编译的功能`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

预处理指令以 # 开始，前面可有空白。它可出现在文件其他位置，也支持宏定义和条件编译。

</details>

### B06　单选　照片题

以下程序的输出结果是\_\_\_\_。

```c
main()
{
    int k=4,m=1,p;
    p=func(k,m); printf("%d,",p);
    p=func(k,m); printf("%d\n",p);
}
func(int a,int b)
{
    static int m=0,i=2;
    i+=m+1; m=i+a+b;
    return(m);
}
```

A. `8,17`

B. `8,16`

C. `8,20`

D. `8,8`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

第一次 i=2+0+1=3，m=3+4+1=8。静态变量保留上次值，第二次 i=3+8+1=12，m=17。

**GCC 实测**

输出

```text
8,17
```

</details>

### B07　单选　照片题

当执行下面程序且输入 ABC 时，输出的结果是\_\_\_\_。

```c
#include <stdio.h>
#include <string.h>
main()
{
    char ss[10]="12345";
    strcat(ss,"6789");
    gets(ss);printf("%s\n",ss);
}
```

A. `ABC`

B. `ABC9`

C. `123456ABC`

D. `ABC456789`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

strcat 后 ss 为 123456789。gets 从起始处写入 ABC 并补结束符，%s 在该结束符停止。gets 已从现代 C 标准移除。

**GCC 实测**

输入

```text
ABC
```

输出

```text
ABC
```

</details>

### B08　单选　照片题

以下叙述中错误的是\_\_\_\_。

A. `用户定义的函数中可以没有return语句`

B. `用户定义的函数中可以有多个return语句，以便可以调用一次返回多个函数值`

C. `用户定义的函数中若没有return语句，则应当定义函数为void类型`

D. `函数的return语句中可以没有表达式`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

一条执行路径遇到 return 即结束当前调用，一次调用只能返回一个结果。void 函数可使用无表达式的 return。

</details>

### B09　单选　照片题

以下程序中的函数 reverse 的功能是将 a 所指数组中的内容进行逆置。程序运行后的输出结果是\_\_\_\_。

```c
void reverse(int a[],int n)
{
    int i,t;
    for(i=0;i<n/2;i++)
    {t=a[i];a[i]=a[n-1-i];a[n-1-i]=t;}
}
main()
{
    int b[10]={1,2,3,4,5,6,7,8,9,10}; int i,s=0;
    reverse(b,8);
    for(i=6;i<10;i++) s+=b[i];
    printf("%d\n",s);
}
```

A. `22`

B. `10`

C. `34`

D. `30`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

reverse(b,8) 只反转前八项，最后四项变成 2、1、9、10，相加为 22。

**GCC 实测**

输出

```text
22
```

</details>

### B10　单选　照片题

以下程序执行后的输出结果是\_\_\_\_。

```c
fun(char p[][10])
{
    int n=0,i;
    for(i=0;i<7;i++)
        if(p[i][0]=='T') n++;
    return n;
}
main()
{
    char str[][10]={"Mon","Tue","Wed","Thu","Fri","Sat","Sun"};
    printf("%d\n",fun(str));
}
```

A. `1`

B. `2`

C. `3`

D. `0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

检查每个字符串首字母。Tue 和 Thu 以 T 开头，计数 2。

**GCC 实测**

输出

```text
2
```

</details>

### B11　单选　照片题

若要打开 A 盘上的 user 子目录下名为 abc.txt 的文本文件进行读、写操作，下面符合此要求的函数调用是\_\_\_\_。

A. `fopen("A:\user\abc.txt","r")`

B. `fopen("A:\\user\\abc.txt","r+")`

C. `fopen("A:\user\abc.txt","rb")`

D. `fopen("A:\\user\\abc.txt","w")`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

r+ 打开已存在的文本文件供读写。C 字符串中的反斜杠需要写成 \\，w 会截断并以写模式打开。

</details>

### B12　单选　照片题

若 fp 是指向某文件的指针，且已读到此文件末尾，则库函数 feof(fp) 的返回值是\_\_\_\_。

A. `EOF`

B. `0`

C. `非零值`

D. `NULL`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

发生读到末尾的情况并置位后，feof 返回非零值。EOF 是若干读取函数的失败返回值，与 feof 的返回约定不同。

</details>

### B13　单选　照片题

若文本文件 f1.txt 中原有内容为 good，则运行以下程序后文件 f1.txt 中的内容为\_\_\_\_。

```c
#include <stdio.h>
main()
{
    FILE *fp1;
    fp1=fopen("f1.txt","w");
    fprintf(fp1,"abc");
    fclose(fp1);
}
```

A. `goodabc`

B. `abcd`

C. `abc`

D. `abcgood`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

w 模式成功打开时将原内容截断，随后写 abc，关闭后文件只含这三个字符。

**GCC 实测**

文件结果

```text
f1.txt → abc
```

</details>

### B14　单选　照片题

下列叙述中错误的是\_\_\_\_。

A. `一个C语言程序只能实现一种算法`

B. `C程序可以由多个程序文件组成`

C. `C程序可以由一个或多个函数组成`

D. `一个C函数可以单独作为一个C程序文件存在`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

一个程序可以实现多种算法，也可以由多个源文件和函数组成。一个函数可放在单独源文件中参与编译链接。

</details>

### B15　单选　照片题

已知字符 'A' 的 ASCII 代码值是 65，字符变量 c1 的值是 'A'，c2 的值是 'D'。执行语句 printf("%d,%d", c1, c2-2); 后，输出结果是\_\_\_\_。

A. `A,B`

B. `A,68`

C. `65,66`

D. `65,68`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

'D' 的 ASCII 值为 68，减 2 得 66。%d 输出提升为整数的 'A' 和 66，逗号来自格式串。

</details>

### B16　单选　照片题

以下叙述中错误的是\_\_\_\_。

A. `C程序中的#include和#define行均不是C语句`

B. `在C语言常用运算符中，赋值运算符的优先级非常低，仅高于逗号运算符`

C. `C程序中，j++ 是一个自增表达式，其运算结果会使变量的值加1`

D. `C程序中，+、-、*、/、%号是算术运算符，可用于整型和实型数的运算`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

% 要求整数操作数，不能直接用于实型数。j++ 表达式产生旧值，同时使 j 加 1。

</details>

### B17　单选　补编练习

以下程序的输出结果是\_\_\_\_。

```c
#include <stdio.h>
int main(void)
{
    int x=2,y=0;
    if(x>0)
        if(x%2) y=1;
        else y=2;
    printf("%d",y);
    return 0;
}
```

A. `0`

B. `1`

C. `2`

D. `编译错误`

> 缺少整题照片。此题为独立编写的同类练习，原题内容未知。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

else 绑定最近一个尚未配对的 if，即 if(x%2)。外层为真，内层为假，故 y=2。

**GCC 实测**

输出

```text
2
```

</details>

### B18　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int x=1,a=0,b=0;
    switch(x){
        case 0: b++;
        case 1: a++;
        case 2: a++;b++;
    }
    printf("a=%d,b=%d\n",a,b);
}
```

A. `a=2,b=1`

B. `a=1,b=1`

C. `a=1,b=0`

D. `a=2,b=2`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

x=1 跳到 case 1。没有 break，继续执行 case 2，因此 a 加两次、b 加一次。

**GCC 实测**

输出

```text
a=2,b=1
```

</details>

### B19　单选　照片题

下列叙述中正确的是\_\_\_\_。

A. `break语句只能用于switch语句`

B. `在switch语句中必须使用default`

C. `break语句必须与switch语句中的case配对使用`

D. `在switch语句中，不一定使用break语句`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

switch 的 break 和 default 均可省略。省略 break 时会继续执行后面的语句，break 也能用在循环中。

</details>

### B20　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
main()
{
    int x=1,a=0,b=0;
    switch(x){
        case 0: b++;
        case 1: a++;
        case 2: a++;b++;
    }
    printf("a=%d,b=%d\n",a,b);
}
```

A. `a=2,b=1`

B. `a=1,b=1`

C. `a=1,b=0`

D. `a=2,b=2`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

x=1 从 case 1 进入，贯穿到 case 2，两次 a++ 和一次 b++ 得 a=2,b=1。

**GCC 实测**

输出

```text
a=2,b=1
```

</details>

### B21　单选　照片题

对于基类型相同的两个指针变量之间，不能进行的运算是\_\_\_\_。

A. `<`

B. `=`

C. `+`

D. `-`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

不能把两个指针相加。赋值可用于兼容指针类型。可移植的指针减法和关系比较要满足标准规定的位置关系，例如同一数组内。

</details>

### B22　单选　照片题

若有说明语句 double *p,a; 则能通过 scanf 语句正确给输入项读入数据的程序段是\_\_\_\_。

A. `*p=&a; scanf("%lf",p);`

B. `*p=&a; scanf("%f",p);`

C. `p=&a; scanf("%lf",*p);`

D. `p=&a; scanf("%lf",p);`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

先 p=&a，再把 p 作为 %lf 对应的 double * 传入 scanf。*p 是 double 值。

</details>

### B23　单选　照片题

有以下程序，执行后输出的结果是\_\_\_\_。

```c
main()
{
    int i=0,s=0;
    do{
        if(i%2){i++;continue;}
        i++;
        s+=i;
    }while(i<7);
    printf("%d\n",s);
}
```

A. `16`

B. `12`

C. `28`

D. `21`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

每次遇奇数 i，先自增再跳到 do-while 的条件判断。参与累加的是 1、3、5、7，和为 16。

**GCC 实测**

输出

```text
16
```

</details>

### B24　单选　照片题

以下程序的输出结果是\_\_\_\_。

```c
main()
{
    int n=4;
    while(n--) printf("%d ",--n);
}
```

A. `2 0`

B. `3 1`

C. `3 2 1`

D. `2 1 0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

每轮条件先 n--，循环体再 --n。由 4 开始，打印 2、0，随后条件用旧值 0 判假。两次输出后都带空格。

**GCC 实测**

输出

```text
2 0 
```

</details>

### B25　单选　照片题

以下程序执行后 sum 的值是\_\_\_\_。

```c
main()
{
    int i,sum;
    for(i=1;i<6;i++) sum+=i;
    printf("%d\n",sum);
}
```

A. `15`

B. `14`

C. `不确定`

D. `0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

sum 是未初始化的自动变量，第一次 sum+=i 就读取其值。按 C 规则行为未定义，选项“不确定”是题库表述。

</details>

### B26　单选　照片题

以下程序执行后的输出结果是\_\_\_\_。

```c
main()
{
    int i,s=0;
    for(i=1;i<10;i+=2) s+=i+1;
    printf("%d\n",s);
}
```

A. `自然数1～9的累加和`

B. `自然数1～10的累加和`

C. `自然数1～9中奇数之和`

D. `自然数1～10中偶数之和`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

i 取 1、3、5、7、9，累加 i+1 即 2、4、6、8、10，总和 30。

**GCC 实测**

输出

```text
30
```

</details>

### B27　单选　照片题

以下程序的运行结果是\_\_\_\_。

```c
#include <stdio.h>
main()
{
    int x=8;
    for(;x>0;x--)
    {
        if(x%3) {printf("%d,",x--); continue;}
        printf("%d,",--x);
    }
}
```

A. `7,4,2,`

B. `8,7,5,2,`

C. `9,7,6,4,`

D. `8,5,4,2,`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

首轮 x=8，打印 8，双重递减后到 6。此轮先 --x 再打印 5，更新后到 4。接下来分别打印 4 和 2，每项带逗号。

**GCC 实测**

输出

```text
8,5,4,2,
```

</details>

### B28　单选　照片题

以下叙述中正确的是\_\_\_\_。

A. `break语句只能用于switch语句体中`

B. `continue语句的作用是：使程序的执行流程跳出包含它的所有循环`

C. `break语句只能用在循环体内和switch语句体中`

D. `在循环体内使用break语句和continue语句的作用相同`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

break 用于循环和 switch，退出最内层相应结构。continue 只结束本轮循环体的剩余部分。

</details>

### B29　单选　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
main()
{
    int x[]={1,3,5,7,2,4,6,0},i,j,k;
    for(i=0;i<3;i++)
        for(j=2;j>=i;j--)
            if(x[j+1]>x[j]){k=x[j];x[j]=x[j+1];x[j+1]=k;}
    for(i=0;i<3;i++)
        for(j=4;j<7-i;j++)
            if(x[j]>x[j+1]){k=x[j];x[j]=x[j+1];x[j+1]=k;}
    for(i=0;i<8;i++) printf("%d",x[i]);
    printf("\n");
}
```

A. `75310246`

B. `01234567`

C. `76310462`

D. `13570246`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
A
```

前半段相邻交换将前四个元素降序排成 7、5、3、1。后半段将后四个元素升序排成 0、2、4、6。连续输出为 75310246。

**GCC 实测**

输出

```text
75310246
```

</details>

### B30　单选　照片题

以下程序执行后的输出结果是\_\_\_\_。

```c
main()
{
    int i,t[][3]={9,8,7,6,5,4,3,2,1};
    for(i=0;i<3;i++) printf("%d ",t[2-i][i]);
}
```

A. `7 5 3`

B. `3 5 7`

C. `3 6 9`

D. `7 5 1`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

按顺序读取 t[2][0]、t[1][1]、t[0][2]，值为 3、5、7。每项后有空格。

**GCC 实测**

输出

```text
3 5 7 
```

</details>

### B31　单选　照片题

以下不能正确定义二维数组的选项是\_\_\_\_。

A. `int a[2][2]={{1},{2}};`

B. `int a[][2]={1,2,3,4};`

C. `int a[2][2]={{1},2,3}`

D. `int a[2][]={{1,2},{3,4}}`

> C、D 项在图中均未见末尾分号。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

二维数组可以省略最外层长度，但必须给出列数。题目考查维度，C、D 在照片中均未见末尾分号，比较声明本身时按补齐分号处理。

</details>

### B32　单选　照片题

以下能正确定义数组并正确赋初值的语句是\_\_\_\_。

A. `int N=5,b[N][N];`

B. `int a[1][2]={2,q471801};`

C. `int c[2][]={{1,2},{3,4}};`

D. `int d[3][2]={{1,2},{3,4}};`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

列数为 2，前两行有完整初值，第三行自动补零。A 未初始化，B 的 q471801 未声明，C 缺少列数。

</details>

### B33　单选　照片题

如下程序的输出结果是\_\_\_\_。

```c
main()
{
    int n[5]={0,0,0},i,k=2;
    for(i=0;i<k;i++) n[i]=n[i]+1;
    printf("%d\n",n[k]);
}
```

A. `不确定的值`

B. `2`

C. `1`

D. `0`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

循环仅给 n[0] 和 n[1] 各加一，n[k] 即 n[2]，仍为初值 0。

**GCC 实测**

输出

```text
0
```

</details>

### B34　单选　照片题

表达式 10!=9 的值是\_\_\_\_。

A. `true`

B. `非零值`

C. `0`

D. `1`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

关系运算结果是 int 类型的 0 或 1。10 与 9 不等，精确结果为 1。

</details>

### B35　单选　照片题

以下选项中，值为 1 的表达式是\_\_\_\_。

A. `1-'0'`

B. `1-'\0'`

C. `'1'-0`

D. `'\0'-'0'`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

'\0' 的值为 0，所以 1-'\0'=1。'0' 和 '1' 是数字字符的编码值。

</details>

### B36　单选　照片题

有以下程序，执行后的输出结果是\_\_\_\_。

```c
main()
{
    int a=1,b=3,c=5;
    int *p1=&a,*p2=&b,*p=&c;
    *p=*p1*(*p2);
    printf("%d\n",c);
}
```

A. `1`

B. `2`

C. `3`

D. `4`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
C
```

*p 指向 c，右侧经另两个指针读取 1 与 3，乘积 3 写回 c。

**GCC 实测**

输出

```text
3
```

</details>

### B37　单选　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
#include <string.h>
main()
{
    char *p="abcde\0fghjik\0";
    printf("%d\n",strlen(p));
}
```

A. `12`

B. `15`

C. `6`

D. `5`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

strlen 在首个显式 \0 停止，之前有 abcde 共 5 个字符。严格可移植的 printf 写法以 %zu 打印 size_t，题面保留 %d。

**GCC 实测**

输出

```text
5
```

</details>

### B38　单选　照片题

若变量 c 为 char 类型，能正确判断出 c 为小写字母的表达式是\_\_\_\_。

A. `'a'<=c<='z'`

B. `(c>='a')||(c<='z')`

C. `('a'<=c)and('z'>=c)`

D. `(c>='a')&&(c<='z')`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
D
```

ASCII 下必须同时满足两个边界。关系式连写会先得到 0 或 1，再与 'z' 比较，|| 只要求一侧成立。

</details>

### B39　单选　照片题

设有条件表达式 (EXP)?i++:j--，则以下表达式中与 (EXP) 完全等价的是\_\_\_\_。

A. `(EXP==0)`

B. `(EXP!=0)`

C. `(EXP==1)`

D. `(EXP!=1)`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

条件运算符依据 EXP 是否非零选择分支。EXP!=0 复现同样的真假判定，数值本身不一定等于 EXP。

</details>

### B40　单选　照片题

若执行下面的程序时从键盘上输入 3 和 4，则输出是\_\_\_\_。

```c
main()
{
    int a,b,s;
    scanf("%d %d",&a,&b);
    s=a;
    if(a<b)s=b;
    s=s*s;
    printf("%d\n",s);
}
```

A. `14`

B. `16`

C. `18`

D. `20`

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
B
```

a=3、b=4，因 a<b，s 更新为 4，再平方为 16。

**GCC 实测**

输入

```text
3 4
```

输出

```text
16
```

</details>

### B41　填空　含补写

以下程序的功能是通过函数 func 输入字符并统计输入字符的个数。输入时用字符 @ 作为输入结束标志。

```c
#include <stdio.h>
long ____; /* 函数说明语句 */
main()
{
    long n;
    n=func();
    printf("n=%ld\n",n);
}
long func()
{
    long m;
    for(m=0;getchar()!='@';____);
    return m;
}
```

> 图中格式符近似 %1d，数字 1 与小写 l 难分，按 long 类型整理为 %ld。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
func(void)；m++
```

函数声明表明返回 long 且不接收参数。每读到一个非 @ 字符就加一，遇 @ 停止，@ 不计数。真实输入还应考虑 EOF。

**GCC 实测**

输入

```text
abc@
```

输出

```text
n=3
```

</details>

### B42　填空　含补写

以下函数把 b 字符串连接到 a 字符串的后面，并返回 a 中新字符串的长度。请填空。

```c
strcen(char a[],char b[])
{
    int num=0,n=0;
    while(*(a+num)!='\0') num++;
    while(b[n]) {*(a+num)=b[n]; num++;____;}
    return(num);
}
```

> 改编：原图条件近似 !=\\o，按字符串结束符补正为 !='\\0'。原题未显式补写新串末尾的空字符，练习时假定 a 的剩余空间足够且已清零。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
n++
```

当前字符写到 a 的末尾，两串的下标都应前进。按题面校注假定目标剩余区已清零。通用写法需另写 a[num]='\0'。

**GCC 实测**

输出

```text
5 abcde
```

</details>

### B43　填空　照片题

下面程序的运行结果是\_\_\_\_。

```c
#define N 10
#define s(x) x*x
#define f(x) (x*x)
main()
{
    int i1,i2;
    i1=1000/s(N);i2=1000/f(N);
    printf("%d %d\n",i1,i2);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
1000 10
```

s(N) 无外括号，1000/s(N) 展开成 1000/10*10，按左结合得 1000。f(N) 有括号，计算 1000/(10*10)=10。

**GCC 实测**

输出

```text
1000 10
```

</details>

### B44　填空　照片题

若 fp 已正确定义为一个文件指针，d1.dat 为二进制文件，请填空，以便为“读”而打开此文件。

```c
fp=fopen(____);
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
"d1.dat","rb"
```

r 表示按读模式打开，b 指定二进制。实际程序应检查返回的文件指针是否为空。

</details>

### B45　填空　照片题

执行下面程序时，输出结果是（ ）。

```c
#include<stdio.h>
main()
{
    int x=1;
    char c='A';
    x+=c;
    {
        int x=2;
        x=x*2;
    }
    printf("%d",x);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
66
```

外层 x 起始为 1，加上 ASCII 'A'=65 得 66。内层 x 是不同对象，块结束后打印外层 x。

**GCC 实测**

输出

```text
66
```

</details>

### B46　填空　照片题

以下程序运行后的输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    int a=3,b=4,c=5,t=99;
    if(b<a&&a<c) t=a;a=c;c=t;
    if(a<c&&b<c) t=b;b=a;a=t;
    printf("%d %d %d\n",a,b,c);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
4 5 99
```

第一条 if 条件假，只跳过 t=a，后两句仍执行，得 a=5、c=99。第二条条件真，t=4，紧随的 b=a、a=t 得 b=5、a=4。

**GCC 实测**

输出

```text
4 5 99
```

</details>

### B47　填空　照片题

已知字母 A 的 ASCII 码为 65，以下程序运行后的输出结果是\_\_\_\_。

```c
#include <stdio.h>
void main()
{
    char a,b;
    a='A'+'5'-'3';
    b=a+'6'-'2';
    printf("%d %c\n",a,b);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
67 G
```

'5'-'3'=2，a 为 'C' 即 67。'6'-'2'=4，b 为 'G'，按 %d %c 分别输出。

**GCC 实测**

输出

```text
67 G
```

</details>

### B48　填空　照片题

下面程序的功能是从键盘上输入若干学生的学习成绩，统计并输出最高成绩和最低成绩，当输入为负数时结束输入。

```c
#include <stdio.h>
void main()
{
    float x,amax,amin;
    scanf("%f",&x);
    amax=x;
    amin=x;
    while(____)
    {
        if(x>amax) amax=x;
        if(x<amin) amin=x;
        scanf("%f",&x);
    }
    printf("\namax=%f\namin=%f\n",amax,amin);
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
x>=0
```

负数是终止标记，0 仍是合法成绩。读到负数时不再更新极值。原程序假定首次输入是有效成绩。

**GCC 实测**

输入

```text
80 0 98 -1
```

输出

```text

amax=98.000000
amin=0.000000
```

</details>

### B49　填空　照片题

以下程序的功能是求出数组 x 中各相邻两个元素的和依次存放到 a 数组中，然后输出。请填空。

```c
main()
{
    int x[10],a[9],i;
    for(i=0;i<10;i++) scanf("%d",&x[i]);
    for(____;i<10;i++)
        a[i-1]=x[i]+____;
    for(i=0;i<9;i++) printf("%d",a[i]);
    printf("\n");
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
i=1；x[i-1]
```

令 i 从 1 到 9，每轮取 x[i-1] 和 x[i]，分别将九个相邻和写入 a[0] 至 a[8]。

**GCC 实测**

输入

```text
1 2 3 4 5 6 7 8 9 10
```

输出

```text
35791113151719
```

</details>

### B50　填空　照片题

给定程序判断一个 5 位数是不是回文数。比如 12321 即是一个回文数，个位与万位相同，十位与千位相同。

```c
#include<stdio.h>
void main()
{
    long gw,sw,qw,ww,x;
    printf("Input x:\n");
    scanf("%ld",&x);
    ww=x/10000;
    qw=x/1000____;
    sw=x/10%10;
    gw=x%10;
    if(gw==ww&&sw==qw) /*个位等于万位并且十位等于千位*/
        printf("Yes.\n");
    else
        printf("No.\n");
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
%10
```

x/1000 去掉后三位，再以 %10 取千位，供十位和千位比较。

**GCC 实测**

输入

```text
12321
```

输出

```text
Input x:
Yes.
```

</details>

### B51　上机　含补写

prog10.c｜给定程序判断一个 5 位数是不是回文数。比如 12321 即是一个回文数，个位与万位相同，十位与千位相同。请在下划线处填入正确内容并删除下划线，使程序得出正确结果。请勿删除 found 标记。

```c
#include<stdio.h>

main()
{
    /*gw为个位；sw 为十位；qw 为千位；ww为万位*/
    long gw,sw,qw,ww,n;
    printf("Input n:\n");
    scanf("%ld",&n);
    ww=n/10000;
    /**********found**********/
    qw=n/____%10;
    sw=n/10%10;
    gw=n%10;
    /**********found**********/
    if(gw==ww&&____)/*个位等于万位并且十位等于千位*/
        printf("Yes.\n");
    else
        printf("No.\n");
}
```

> 右侧题窗部分出框，操作要求按上下文补述。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
1000；sw==qw
```

n/1000%10 提取千位。个位和万位相等，同时十位和千位相等，即满足五位数回文条件。

**GCC 实测**

输入

```text
12341
```

输出

```text
Input n:
No.
```

</details>

### B52　上机　照片题

modi71.c｜fun 函数根据形参 m 计算 t = 1 + 1/2 + 1/3 + 1/4 + … + 1/m。例如输入 5，则应输出 2.283333。请改正程序中的错误或在横线处填上适当的内容并把横线删除，使它能得出正确结果。不要改动 main 函数，不得增行或删行，也不得更改程序的结构。

```c
#include <conio.h>
#include <stdio.h>
#include <stdlib.h>
double fun(int m)
{
    double t=1.0;
    int i;
    for(i=2;i<=m;i++)
/*************found************/
        t+=1.0/k;
/*************found************/
    ____

}

main()
{
    int m;
    system("cls");
    printf("\nPlease enter 1 integer number:");
    scanf("%d",&m);
    printf("\nThe result is %lf\n",fun(m));
}
```

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
t+=1.0/i;；return t;
```

循环变量是 i，用其作分母，1.0 保证浮点除法。累加从 2 到 m，首项 1 已在初始化时加入。

**GCC 实测**

输入

```text
5
```

输出

```text

Please enter 1 integer number:
The result is 2.283333
```

</details>

### B53　上机　含补写

modi84.c｜函数 fun 判断一个整数 m 是否是素数，若是返回 1，否则返回 0。在 main 函数中，若 fun 返回 1，输出 YES，若 fun 返回 0，输出 NO!。请改正程序中的错误，使它能得出正确结果。不要改动 main 函数，不得增行或删行，也不得更改程序的结构。

```c
#include <conio.h>
#include <stdio.h>
#include <stdlib.h>

int fun(int m)
{   int k=2;
    while (k<=m&&(m%k))
/*************found************/
      k++
/*************found************/
    if (m=k)
     return 1;
    else return 0;
}

main()
{int n;
 system("cls");
 printf("\nPlease enter n:");scanf( "%d",&n);
 if (fun(n)) printf("YES\n");
 else printf("NO!\n");
}
```

> 题窗右边缘缺字，要求按可见文字补述。k++ 后无分号，m=k 为单等号。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
k++;；if (m==k)
```

从 2 起试除。找到第一个约数便停止，若直到 m 才找到，则 m 是素数。赋值 m=k 会改变 m，必须改用比较。

**GCC 实测**

输入

```text
17
```

输出

```text

Please enter n:YES
```

</details>

### B54　上机　含补写

prog2.c｜编程计算并输出 n（包括 n）以内能被 5 或 9 整除的所有自然数的倒数之和。例如 n=20，则输出结果为 0.583333。注意 n 的值要求不大于 100。请在下划线处填入正确的内容并删除下划线，使程序得出正确的结果，请勿删除 found 标记。

```c
#include<stdio.h>
void main()
{ int i,n;
  double sum=0.0;
  printf("Please input n:");
  scanf("%d",&n);
  /**********found**********/
  for(i=1;i<=____;i++)
      /**********found**********/
      if(i%5==0||i%____==0)
          sum+=1.0/i;
  printf("sum=%f\n",sum);
}
```

> 右侧题窗末尾出框，按代码和示例补述。

<details>
<summary>参考答案与解析</summary>

**参考答案**

```text
n；9
```

i 从 1 遍历到 n，排除零作分母。逻辑或保证同时被 5 和 9 整除的数也只累加一次。

**GCC 实测**

输入

```text
20
```

输出

```text
Please input n:sum=0.583333
```

</details>

