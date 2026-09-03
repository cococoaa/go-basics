

# go基本语法

## 变量 

变量的数据类型

- bool/string/int（整数）/uint(非负数的整数)/byte（单字符，非中文）/rune（单字符，中文/表情）/float（浮点数）

- **整数和浮点数不能直接比较**

- ```go
  var(
      ToBe   bool       = false
  	MaxInt uint64     = 1<<64 - 1
  	z      complex128 = cmplx.Sqrt(-5 + 12i)
     )
  ```

常量像变量一样声明，但带有关键字。`const`常量可以是字符、字符串、布尔值或数值。**常量不能用语法声明。`:=`**

var+变量名+数据类型（var i int）短声明：变量名：=

短声明只能在函数内部使用，不能在函数外使用，

Go语言在定义变量时，如果赋值了，可以不写变量类型，但是当只声明不赋值的时候，就要写出数据类型，赋值 = 能推断 → 不用写类型不赋值 = 不能推断 → 必须写类型

true和false是bool值，赋值时不用加“ ”，而字符串必须加

（var a，b=true，“no！”）

bool 不赋值 → 自动是 false   int 不赋值 → 自动是 0   string 不赋值 → 自动是 ""

**Go 语言规定：**

- **大写开头**（如 `Pi`, `Println`）：**公开的**，别的包能调用

- **小写开头**（如 `pi`, `println`）：**私有的**，只能在自己包里用

- 你天天用的 `fmt.Println` 也是一个道理：

  

  ```
  fmt.Println("hello") 
  ```

  - `P` 大写 → 公开，你才能用
  - 如果是 `fmt.println`（小写 p）→ 报错！

## 函数

函数定义：func 函数名（函数参数名+数据类型）返回数据类型{

return 返回值}**//花括号{必须跟在后面不能换行，返回数据类型没有可以不写**

```go
func swap(x, y string) (string, string) {
	return y, x
}

func main() {
	a, b := swap("hello", "world")
	fmt.Println(a, b)
}
```

```go
func add(numberList...int){
    var sum int
    for_,v:=range numberList{
        sum+=v
    }
}//参数名...等同于数组/切片，表示传入多个参数
func main(){
    add(1,2,3)
}
```



一个函数可以接受零个或多个参数。注意类型位于变量名*之后*。当两个或以上连续的命名函数参数共享同一类型时，除了最后一个外，其他类型都可以省略。

（x int，y int）——>(x,y int)

## 匿名函数

```go
func(形参列表) 返回值列表 {
    函数体
}(实参列表)
```

```go
go func(c chan int) {
	time.Sleep(500 * time.Millisecond)
	c <- 100
}(ch)
```



```go
package main

import "fmt"

func main() {
    // 匿名函数：打印一句话
    func() {
        fmt.Println("我是匿名函数！")
    }() // 直接执行

    // 带参数的匿名函数
    func(msg string) {
        fmt.Println("你输入了：", msg)
    }("Hello")
}

```

没有函数名 → **匿名函数**

写完加 `()` → **立刻执行**

### 返回值

```go
func fun1(){
    return//return也可以不写
}//无返回值
func fun2（） int{
    return 1
}//单返回值
func fun3（） （int，bool）{
    return 1,true
}//多个返回值的时候，要加（）
func fun4（） （name  string）{
    return ”abc“
}//相当于先定义再赋值，定义一个名为name的string型变量，并将其赋值为”abc“
```

**不能在函数里再定义函数，所以用匿名函数**

```go
func main(){
    var getName=func()string{
        return " "
    }
}
```



## 输入输出

**scan不能传整个数组/切片，一次仅支持输入一个值 **

**fmt.Scan(&index)**//读到空格/回车就停

**fmt.Scanf("%d", &age)**//可以格式化输入，省略printf

**reader := bufio.NewReader(os.Stdin) **

**text, _ := reader.ReadString('\n')**//bufio.Reader读整行

```go
import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	// 1. 创建一个读入对象
	reader := bufio.NewReader(os.Stdin)

	fmt.Print("请输入一行内容：")

	// 2. 读取一整行（直到按回车）
	text, _ := reader.ReadString('\n')

	// 3. 输出结果
	fmt.Println("你输入的是：", text)
}
```





` pirntln（）`：将（）中所有内容依次打印

**”，“在Go中起分隔符的作用**

**`fmt.Println(a, b, c)`**

直接打印，自动加空格、自动换行，不用管格式。

**`fmt.Printf("格式", 参数)`**

```go
fmt.Println(
		pow(3, 2, 10)，
		pow(3, 3, 20)，
	)//fmt.Println( ) 是「函数参数列表」多个参数必须用逗号 , 分隔，换行不算分隔
var(
    ToBe   bool       = false
	MaxInt uint64     = 1<<64 - 1
	z      complex128 = cmplx.Sqrt(-5 + 12i)
   )//var() 块里：换行 = 新变量，不用逗号
```



自己定怎么显示（保留几位小数、整数、字符串、对齐...），不自动换行。

`%v` 万能通用

`%d` 整数

`%f` 小数

`%s` 字符串

## 循环

```go
for i := 0; i < 10; i++ {
		sum += i
	}
```

Go的for循环没有（），用；分隔，基本循环由三个组成部分组成

- 初始化语句：在第一次迭代前执行
- 条件表达式：每次迭代前都被评估
- 帖子声明：每次迭代结束时执行

其中初始化语句和帖子声明可以不要

```go
func main() {
	sum := 1
	for ; sum < 1000; {
		sum += sum
	}
	fmt.Println(sum)
}//只有条件的循环可以去掉;
```

```go
for z:=0;z<=x^(1/2){}//错误写法
//正确写法应该是for z:=0;z<=x^(1/2);{}
```

**for 循环内部定义的变量出了循环 `{}` 就不存在 ；在 `for` 里定义 → 只能在循环里用在函数开头定义 → 整个函数都能用**

如果条件也不要将是死循环；

## IF

if和for一样，不必要加（），**if 语句可以先执行一行代码，再判断条件，用";"分隔**

```go
if v := math.Pow(x, n); v < lim //先算v=x^n,再判断v是否小于lim
```

错误写法

```go
if 条件
{z++}
```

正确写法

```go
if 条件 {
} else {
}
```

**if 条件写完必须紧跟 {不能换行！不能换行！;且else 必须跟在 } 后面，不能换行！**

**Go 的 `if` 必须跟一个 `bool` 类型的条件**，不能像某些语言那样写空的 `if {`

比如 `if true {` 或 `if 1 > 0 {` 之类

```go
func main() {
	vex := []int{1, 2, 2, 3, 3, 3, 4}
	seen := make(map[int]bool)
	result := make([]int, 0)
	for _, v := range vex {
		if !seen[v] {
			seen[v] = true
			result = append(result, v)
		}
	}
	fmt.Println(result)
}
```

## switch case ##

```go
switch num{
    case 1:
    case 2:
    default:
}
```

**switch的case里用break只能跳出break循环，要想跳出外层死循环，用break+标签**

```go
package main

import "fmt"

func main() {
	// 给死循环打上标签：loop
loop:
	for { // 死循环
		var num int
		fmt.Print("请输入指令(0退出，1/2测试)：")
		fmt.Scan(&num)

		switch num {
		case 0:
			fmt.Println("退出程序")
			break loop // 跳出标签为 loop 的循环（终止死循环）
		case 1:
			fmt.Println("执行功能1")
		case 2:
			fmt.Println("执行功能2")
		default:
			fmt.Println("无效指令")
		}
	}
	fmt.Println("循环已结束")
}
```

**在函数内部，用 `return` 可以直接终止当前函数，连带跳出循环和 `switch`,但是会使当前函数直接结束，break只是跳出循环，循环后的部分仍可执行**

**defer延期语句将函数的执行推迟到周围的 函数返回**

```go
func main() {
	defer fmt.Println("world")

	fmt.Println("hello")
}//输出hello world
func main() {
	fmt.Println("counting")

	for i := 0; i < 10; i++ {
		defer fmt.Println(i)
	}

	fmt.Println("done")
}//输出 done 9 8 7 6....
```

## 指针&结构体

```go
type Vertex struct {
	X, Y int
}//定义结构体
```



```go
func main() {
	v := Vertex{1, 2}  // 定义结构体变量 v
	p := &v            // p 是指向 v 的指针
	p.X = 1e9          // 通过指针修改 v 的 X
	fmt.Println(v)     // 输出 v
}
```

**指针访问结构体成员，不用写 `\*`，直接用 `.`**

也就是说：go运行

```
p.X 等价于 (*p).X
```

`p = &Vertex{1, 2}`

**取结构体的地址（指针）等价于先创建再取地址**

结果：`&{1 2}`

## 数组

- 定义`var a [10]int=[10]int{1,2,3....}`

- 短声明`primes := [6]int{2, 3, 5, 7, 11, 13}`

**一个数组 / 切片，只能存同一种类型的数据,如果不用空接口，没法实现往一个数组/切片中存不同类型的值**

### 切片

**切片由指定两个指标组成，低和 高限期，中间用冒号分隔,其中包括第一个 元素，但排除最后一个,例如下列程序中包含元素1至3**

```go
func main() {
	primes := [6]int{2, 3, 5, 7, 11, 13}

	var s []int = primes[1:4]
	fmt.Println(s)
}
```

**切片不存储任何数据， 它只是描述底层数组的一个部分。改变切片的元素会修改 其底层数组的对应元素。其他共享相同底层数组的切片也会看到这些变化。**

**截取 `s[low:high]` 规则：**

- 新长度 = high - low
- 新容量 = 原容量 - low
- 截取时 可以超过长度，但不能超过容量

#### 结构体数组

```go
s := []struct {
		i int
		b bool
	}{
		{2, true},
		{3, false},
		{5, true},
		{7, true},
		{11, false},
		{13, true},
	}
```

等价于

```go
type MyStruct struct {
	i int
	b bool
}

s := []MyStruct{
	{2, true},
	{3, false},
	...
}
```

利用append函数往结构体切片中传值

```go
package main

import "fmt"

// 定义一个结构体
type Student struct {
	Name string
	Age  int
}

func main() {
	// 定义一个【空的结构体切片】
	var students []Student

	// ✅ 用 append 往里面加结构体！
	students = append(students, Student{"张三", 18})
	students = append(students, Student{"李四", 20})

	// 打印看看
	fmt.Println(students)
}
```



## 切片 `s[low : high]`

1. **low = 指针要移动到的起始位置**
2. 新容量 = 底层数组总长度 **减去 low**
3. 新长度 = high - low

### **前面的数字 = 指针往后跳几步**

### **后面的数字 = 指针停在哪里**

### 总结

- **`s[N:]` → 指针从第 N 个位置开始**
- **`s[:N]` → 指针从 0 开始，长度到 N**
- **`s[a:b]` → 指针从 a 开始，长度到 b**

```
var arr []int
```

- 切片零值：**nil**
- len=0，cap=0

```
arr := []int{}
```

- 非 nil 空切片
- len=0，cap=0

```
arr := make([]int,0)
```

- 非 nil 空切片

- len=0，cap=0

  ### 序列化 JSON（高频踩坑点）

  - nil 切片序列化 → `null`
  - 非 nil 空切片序列化 → `[]`

  `s := make([]int, len值, cap值)`

  如果cap>len，**能访问的下标只有0~len-1，容量多出来的空间不能直接下标读写**，只是预分配备用内存。

  ```go
  s := make([]int, 2, 5)
  // len=2，cap=5
  fmt.Println(s) // [0 0]
  
  s[0] = 1
  s[1] = 2
  // s[3] = 99 直接 panic：索引越界
  ```

  len 是真实元素个数，cap 只是内存上限,**cap多出来的位置不能直接赋值，下标只认 len 范围，超出必崩溃。想填充后面只能用 append 拉长 len**

  **零值只填充 len 范围内**

  ```
  make([]int, 3, 10)
  ```

  只有前 3 位是 0，后面 7 块内存只是分配了、没初始化填充数值，你访问不到。

  ```go
  arr1:=make([]int,n1+n2)
  arr2:=make([]int,n1,n1+n2)
  arr1=append(arr1,1)//从下标n1+n2处开始加，len(arr1)=n1+n2+1
  //cap(arr1)=(n1+n2)*2
  arr2=append(arr2,1)//从下标n1+1处开始加，len(arr2)=n1+1,cap(arr2)=n1+n2如果n1+n2>n1+1
  ```

  ```go
  package main
  import "fmt"
  
  func main() {
  	n1, n2 := 2, 3
  	s1 := make([]int, n1+n2)
  	fmt.Println("s1初始", len(s1), cap(s1))
  	fmt.Println("s1初始数值：", s1)
  	s1 = append(s1, 1)
  	fmt.Println("s1追加后", len(s1), cap(s1))
  	fmt.Println("s1追加后数值：", s1)
  
  	s2 := make([]int, n1, n1+n2)
  	fmt.Println("s2初始", len(s2), cap(s2))
  	fmt.Println("s2初始数值：", s2)
  	s2 = append(s2, 1)
  	fmt.Println("s2追加后", len(s2), cap(s2))
  	fmt.Println("s2追加后数值：", s2)
  }
  s1初始 5 5
  s1初始数值： [0 0 0 0 0]
  s1追加后 6 10
  s1追加后数值： [0 0 0 0 0 1]
  s2初始 2 5
  s2初始数值： [0 0]
  s2追加后 3 5
  s2追加后数值： [0 0 1]
  ```

  

### make函数

**make 给长度 > 0的 slice：预先填满元素零值len=0 的 slice、map、chan：只是空容器，无预填充零值**

`a:=make([]int,len,cap)//b := make([]int, 0, 5)`

**make只能创建空切片/map，不能在make里直接初始化值**

**make 可以创建空切片，但必须至少传第二个参数（长度）。不能省略：**

```go
make([]int)       // ❌ 编译错误：expects 2 or 3 arguments
make([]int, 0)    // ✅ 空切片，len=0, cap=0
make([]int, 0, 10) // ✅ 空切片，len=0, cap=10
var s []int       // ✅ nil 切片，len=0，append 也能用
```

注意这和 map / channel 不一样——它们可以只传一个参数：

```go
make(map[string]int) // ✅
make(chan int)       // ✅
```

## append扩容函数

```go
var s []int
s = append(s, 2, 3, 4)
//也可以直接在append函数里初始化切片
s := append([]int{}, 1, 2, 3)
s := append([]int{10, 20}, 30, 40)
s := append( []int{}, []int{1,2,3}... )//... 表示把切片打散成单个元素等价于：append([]int{}, 1,2,3)
```

**append 的第一个参数必须是切片**

不管这个切片是：

- 变量

- nil 切片

- 刚初始化的匿名切片

  **append不能往一个切片中加另一个切片，即第二个参数不能是切片**

  `s:=append(s1,s2)`

  ## Go 里用 append 一般用 **切片**，不是数组

  Go 的**数组长度固定**，不能用 append

  **切片**可以动态添加，所以我们一般用：
  
  `[]结构体类型` → 结构体切片
  
  ```go
  package main
  
  import "fmt"
  
  // 定义一个结构体
  type Student struct {
  	Name string
  	Age  int
  }
  
  func main() {
  	// 定义一个【空的结构体切片】
  	var students []Student
  
  	// ✅ 用 append 往里面加结构体！
  	students = append(students, Student{"张三", 18})
  	students = append(students, Student{"李四", 20})
  
  	// 打印看看
  	fmt.Println(students)
  }
  ```
  
  

## range遍历函数

```go
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}
for i, v := range pow 
//如果不需要下标，可以用 下划线 _ 丢掉
for _, v := range pow 
//如果只要下标
for i := range pow
//例子
func main() {
	pow := make([]int, 10)
	for i := range pow {
		pow[i] = 1 << uint(i) // == 2**i
	}
	for _, value := range pow {
		fmt.Printf("%d\n", value)
	}
}
```

**`range` 是从头到尾完整遍历，固定从索引 0开始，range 本身不能直接指定从非 0 索引开始遍历，但可以用切片截取实现从第N个开始遍历**

```go
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}

func main() {
	// 👇 关键：pow[3:] 表示从索引3开始到末尾
	for i, v := range pow[3:] {
		fmt.Printf("索引=%d 值=%d\n", i, v)
	}
}
```



## 二维数组/切片

```go
board := [4][3]string{
    []string{"_", "_", "_"},
    []string{"_", "_", "_"},
    []string{"_", "_", "_"},
    []string{"_", "_", "_"},
}//board[行][列]前行后列
```

## map

```
map[键类型]值类型，键只能是基础类型 (string/int)，值类型可以是结构体
```

```go
type Vertex struct {
	Lat, Long float64
}

var m map[string]Vertex//声明map变量

func main() {
	m = make(map[string]Vertex)//用make（）初始化map后map才能使用
	m["Bell Labs"] = Vertex{
		40.68433, -74.39967,
	}
	fmt.Println(m["Bell Labs"])
}
```

- map 是键值对（key-value）

- **声明后必须 `make` 初始化才能用**

var map = nil map：只读不可写，序列化 null

make map = 空可用 map：读写随意，序列化 {}

```go
var m1 map[string]int
m1["a"] = 1  // ❌ 直接panic：赋值nil map
m2 := make(map[string]int)
m2["a"] = 1  // ✅ 完全正常

val, ok := m1["xxx"]
// nil map读取不存在key：返回值类型零值，ok=false
// 和make空map读取结果一模一样
```



- `var count map[rune]int`，是  nil map，不能往里写值。需要先 `make`：

  

  ```go
  var count = make(map[rune]int)
  ```

```go
type Vertex struct {
	Lat, Long float64
}

var m = map[string]Vertex{
	"Bell Labs": Vertex{
		40.68433, -74.39967,
	},
	"Google": Vertex{
		37.42202, -122.08408,
	},
}//直接一步初始化 map，不需要 make！

var m = map[string]Vertex{
	"Bell Labs": {40.68433, -74.39967},  // 👈 省略 Vertex{}
	"Google":    {37.42202, -122.08408}, // 👈 省略 Vertex{}
}//因为值的类型已经是 Vertex，所以可以省略结构体类型
```

**格式：`map[键类型]值类型{ 键:值, 键:值, }最后一个元素后面必须加逗号`**

```go
func main() {
	m := make(map[string]int)//创建map

	m["Answer"] = 42
	fmt.Println("The value:", m["Answer"])

	m["Answer"] = 48
	fmt.Println("The value:", m["Answer"])

	delete(m, "Answer")
	fmt.Println("The value:", m["Answer"])

	v, ok := m["Answer"]
	fmt.Println("The value:", v, "Present?", ok)
    //返回map的值和键是否存在两个数
}
```

**delete(map, key)** map是map名，key是map中某个key的键名

例如：`delete(m, "Answer")`

	m:=make(map[string]Point){
		"上海":{10086},
		"北京":{10068},
		//make(map[string]Point){...} — make 和复合字面量不能一起用，要么用字面量 map[string]Point{...}，要么先 make 再逐个赋值

**查询**

```go
val, ok := map[key]
if ok { 存在 } else { 不存在 }
```

**map的key必须是可比较类型：基础类型、结构体、指针、数组。**

指针 `*Client` 完全可比较：两个指针相等 = 指向同一个内存地址；不同地址哪怕结构体内容一模一样，也不相等。

**如果用指针,必须先创建实例（分配内存），拿到有效指针，才能作为 key 存入 map**

```go
var cli *Client // nil空指针，没有实际结构体
r.users[cli] = true // 能存，但无法收发消息，操作cli.Send直接panic
//正确写法
cli := &Client{
    Name: "小红",
    Send: make(chan string,20),
}
```

### 补充：map 存储 key 仅保存指针地址，不拷贝结构体

`map[*Client]bool` 里存的只是指针值（8 字节地址），不会复制整个 Client 结构体，内存开销极小。修改 `cli.Name`，map 里对应的 key 不受影响（key 是地址，不是结构体内容）。

# channel

### 通道规则硬性规定

- 不允许关nil通道
- 不允许重复close同一通道，即每个通道只能被close一次，用once来确保
- 可以读已关闭通道，有数据读数据，没数据读类型零值，但是不能写和关已关闭通道

Go 语言：**一个 channel 只能 close 一次，重复 close 直接 panic 空指针**

原因：每个 make 创建出来的 channel 内部有一个布尔标识 `closed`：

1. 初始：`closed = false`
2. 第一次 `close(ch)`：把标记改成 `closed = true`
3. 第二次再执行 `close(ch)`：检测到已经是 true，直接抛出 panic

语言规范硬性规定：**不允许重复关闭已关闭通道**。

## 4. 使用区分

**time.after返回的通道，数据被接收后该通道作废，无任何数据写入**

- **单次超时 → After 放 case 里**

```
select{
case <-ch:
case <-time.After(300*time.Millisecond):
}
```

每次 select 新建定时器，等待本次操作 300ms 超时。

- **全局限时 → After 放循环外面**

```
end := time.After(1*time.Second)
for{
    select{
    case <-ch:
    case <-end: return
    }
}
```

- **周期性轮询 → Tick**

```
t := time.Tick(200*time.Millisecond)
for{
    select{
    case <-t:
        // 每200ms执行一次
    }
}
```

**var ch1 chan int//ch=nil,不能写入数据**

ch2:=make(chan int),channel必须用make初始化后才可以写入数据

for v:=range ch遍历通道，当通道close且数据读完循环正常退出不堵塞

## 1、通道正常打开、无数据

```
ch := make(chan struct{})
```

执行 `<-ch`：**永久阻塞**，等着别人发数据。

## 2、通道正常打开、缓冲区有数据

`<-ch`：直接拿走一条数据，立刻放行。

```go
stopChan := make(chan bool, 1)
// 关闭端
stopChan <- true//传false也行，反正随便传一个值让通道放行  
// 主线等待
<-stopChan
```

局限：只能唤醒一个 goroutine；如果有多个协程同时 `<-stopChan`，只有一个能拿到值被唤醒，其他继续卡死。

## 3、通道被 close（关键）

通道打上「已关闭」标记，此时读取逻辑变了：

1. 如果缓冲区还有残留数据：先把旧数据读完；
2. 缓冲区空了之后，再读不会阻塞，**直接返回该类型零值**。

只要通道标记为关闭，读取操作永远不会阻塞，直接放行。

```go
stopChan := make(chan struct{})
// 关闭端
close(stopChan)
// 任意多个协程等待：<-stopChan
```

特性：通道一旦关闭，**所有正在读取这个通道的 goroutine 会全部同时唤醒**，适合广播通知所有协程退出，优雅退出场景首选。

为什么用`stopChan := make(chan struct{})`做信号通道，不用int/bool

```go
零内存开销
int、bool 都要占字节，空结构体完全不占内存，只利用通道的关闭信号机制，不传递实际数值。
我们根本不需要传内容，只需要一个 “通知开关”
我们不在乎通道里存什么，只在乎两种状态：
通道没关闭：<-stopChan 阻塞
通道关闭：<-stopChan 立刻放行
```

1. nil 通道

   变量无底层实体：读、写都会永久阻塞；执行 close 直接 panic。

2. 正常打开未关闭通道

   有底层内存，可读可写；无数据读取阻塞、无缓冲写入阻塞。

3. 已关闭通道

   底层实体保留、标记关闭：

- 读取：有残留数据先读数据，无数据直接返回零值 + ok=false，不阻塞；
- 写入：直接 panic；
- 变量绝对不等于 nil。

`make` 出来的通道永远不可能变成 nil，无论关没关；

close 只是修改通道内部的关闭标识，不会销毁通道、不会置空变量；

nil 只能是声明后没 make 的零值状态。

##### `for range 通道` 的固定语法规则

`for range ch` 会持续从通道读取数据：

1. 通道里**没数据** → 循环阻塞等待，不占用 CPU；
2. 通道**收到一条数据** → range 取出数据，执行一次循环体；
3. 通道被 close → range 循环自动彻底退出。

```go
tk := time.NewTicker(2 * time.Second)
	defer tk.Stop()
	fmt.Println("开始等待")
	count := 0
	for range tk.C {
		count++
		fmt.Printf("第%d次触发\n", count)
		if count >= 3 {
			break
		}
	}
```



# encoding/json

**json书写格式**

类似于map的键值对，key必须是字符串，value可以是字符串、数字、布尔、数组、对象、null

`"键" : 值`

- key要加`""`
- 最后一个字段后面不能有`,`

```go
{
    "key": "value",
    "number": 123,
    "boolean": true,
    "nothing": null,
    "array": [
        1,
        2,
        3
    ],
    "nested": {
        "inner": "value"
    }
}
//类型	写法	示例
字符串	用双引号包裹	"name": "张三"
数字	直接写	"age": 25
布尔值	直接写	"active": true
空值	直接写	"data": null
数组	用 []	"tags": ["a", "b"]
对象	用 {}	"address": {"city": "北京"}
```

json 只有三种数据：对象`{}`、数组`[]`、基础值 (string/number/bool/null)

```go
json:"name"：自定义 json 键名
json:"-,omitempty"：- 永远忽略此字段，不序列化
omitempty：空值、0、nil 时省略该字段
```

- 1 .**序列化：`json.Marshal(v any) ([]byte, error)`**

```
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Username string `json:"uname"`
	Age      int    `json:"age,omitempty"`
}

func main() {
	u := User{Username: "张三", Age: 20}
	//序列化返回[]byte
	data, err := json.Marshal(u)
	if err != nil {
		panic(err)
	}
	fmt.Println(string(data))
	//输出：{"uname":"张三","age":20}
}
```

- **2.反序列化：json.Unmarshal([]byte,&变量指针)**

必须传**地址**，函数内部修改原变量值

```
func main() {
	jsonStr := `{"uname":"李四","age":18}`
	var u User
	err := json.Unmarshal([]byte(jsonStr), &u)
	if err != nil {
		panic(err)
	}
	fmt.Println(u) //{李四 18}
}
```

- **3.用map接受JSON**

```
func main() {
	str := `{"name":"小王","score":95}`
	var m map[string]any
	json.Unmarshal([]byte(str), &m)
	fmt.Println(m["name"], m["score"])
}
```

- **4.json<-->go切片**

```
type Book struct {
	Title string `json:"title"`
}
func main() {
	jsonArr := `[{"title":"go编程"},{"title":"java"}]`
	var books []Book
	json.Unmarshal([]byte(jsonArr), &books)
	fmt.Println(books)
}
```

```go
json.Unmarshal` 要求 Go 类型和 JSON 结构**严格对应**。`[` 只能对应 Go 的 `[]切片`，`{` 才能对应 `map` 或 `struct
```

| JSON 结构    | 对应 Go 类型               |
| ------------ | -------------------------- |
| `[...]` 数组 | `[]T` 切片                 |
| `{...}` 对象 | `struct` 或 `map[string]T` |

**`[` 配切片，`{` 配 map/struct——不能混。** 你的 JSON 最外层是 `[`，所以 Go 端必须用 `[]` 来接。

## os

#### 文件读取

`os.ReadFile` 只会**读取文件**，文件不存在直接返回错误，不会自动创建文件

os.ReadFile(filename string) ([]byte, error)

```go
data, err := os.ReadFile("test.json")
if err != nil {
    // 处理错误
}
```

#### 文件写入

os.WriteFile(filename string, data []byte, perm fs.FileMode) error

**把字节数据写入文件，文件不存在则创建，存在则覆盖**

```go
content := []byte("hello")
_ = os.WriteFile("a.txt", content, 0644)
```

#### 判断文件是否存在

```go
// 判断文件是否不存在
if os.IsNotExist(err) {
    fmt.Println("文件不存在")
}
```

`os.Exit(code int)`：终止程序，`code=0` 正常退出，非 0 异常退出

##### 文件不存在则创建

- 先读，不存在就创建空文件

```go
data, err := os.ReadFile("test.txt")
if err != nil {
    // 文件不存在则创建空文件
    if os.IsNotExist(err) {
        _, err = os.Create("test.txt")
    }
}
```

- 读写打开

```go
// O_RDWR:读写 | O_CREATE:不存在则创建 | O_APPEND:追加
f, err := os.OpenFile("test.txt", os.O_RDWR|os.O_CREATE, 0644)
if err != nil {
    panic(err)
}
defer f.Close()
```

## Flag

```go
package main

import (
	"flag"
	"fmt"
)

func main() {
	// 1. 定义参数
	name := flag.String("name", "默认名字", "指定用户名")
	age  := flag.Int("age", 20, "指定年龄")

	// 2. 解析命令行参数（必须写）
	flag.Parse()

	// 3. 使用参数（返回的是指针，要 * 取值）
	fmt.Println("姓名：", *name)
	fmt.Println("年龄：", *age)
}
```

`flag.Args()` 返回解析完 flag 后，剩下的普通参数切片

`flag.XXX` 返回**指针**，取值要加 `*`；`XXXVar` 绑定现有变量，无需解指针

### flag+os+json综合使用

**json 作用**

`Marshal` 结构体→字节（存文件）；`Unmarshal` 字节→结构体（读文件）。

**固定组合模板**

加载数据 (`os.ReadFile`+`json.Unmarshal`) → 处理 flag 参数 → 业务逻辑 → 保存数据 (`json.Marshal`+`os.WriteFile`)

**os操作的是[]byte,所以必须用json来转参数的类型**

## net/http

#### 服务端

- Handler

  ```go
  // 方式1：结构体实现接口，用 Handle
  type H struct{}
  func (h H) ServeHTTP(w http.ResponseWriter, r *http.Request) {}
  http.Handle("/a", H{})
  
  // 方式2：普通函数，必须用 HandleFunc
  func hello(w http.ResponseWriter, r *http.Request) {}
  http.HandleFunc("/b", hello)
  // 等价底层：http.Handle("/b", http.HandlerFunc(hello))
  ```

  http.Handle

  ```go
  func Handle(pattern string, handler Handler)
  //第二个参数要求是实现http.Handler接口的类型
  ```

  http.HandleFunc

  ```go
  func HandleFunc(pattern string, handler func(ResponseWriter, *Request))
  //第二个参数直接接收普通函数（签名匹配 func(w http.ResponseWriter, r *http.Request)）
  ```

- ResponseWriter

```go
// 1. 设置响应头
w.Header().Set("Content-Type", "text/plain;charset=utf-8")
w.Header().Set("Server", "Go-Server")

// 2. 设置状态码（必须在Write之前调用）
w.WriteHeader(http.StatusOK)       // 200
w.WriteHeader(http.StatusNotFound)  //404
w.WriteHeader(405)                 //方法不允许

//3. 写入响应体
w.Write([]byte("返回内容"))
fmt.Fprintf(w, "数字：%d", 123)
```

**使用顺序必须是先设置响应头，再状态码，最后写入响应体**

一旦调用w.Write(),底层会自动默认写出 `200 OK`，之后再调用 `WriteHeader` 无效。

```GO
// 正确
w.WriteHeader(404)
w.Write([]byte("页面不存在"))

// 错误：Write先走了，状态码锁死200
w.Write([]byte("xxx"))
w.WriteHeader(404) // 不生效
```

- 写入响应体

```go
// 写法1
w.Write([]byte("数字：123"))

// 写法2
fmt.Fprintf(w, "数字：%d", 123)
```

`fmt.Fprintf` 内部最后一定会调用 `w.Write`：

`func Fprintf(w io.Writer, format string, a ...any) (n int, err error)`

1. Fprintf 先把你给的格式化字符串拼好
2. 转成 `[]byte`
3. 调用 `w.Write` 塞进响应流

- 启动服务：ListenAndServe

`func ListenAndServe(addr string, handler Handler) error`

第二个参数传`handler` 类型是 **`http.Handler` 接口**

常见传参：**传 mux（\*ServeMux）**

`ServeMux` 本身实现了 Handler 接口。

请求进来 → mux.ServeHTTP → mux 匹配路由 → 分发到对应路由的 handler

```go
mux := http.NewServeMux()
mux.Handle("/", MyHandler{})
http.ListenAndServe(":8080", mux)
```

**传 nil**

填 nil 时，底层自动替换成包内置的全局路由：`http.DefaultServeMux`

```go
// 等价 http.ListenAndServe(":8080", http.DefaultServeMux)
http.ListenAndServe(":8080", nil)
```

1. 直接传自定义 Handler 结构体

   整个服务所有路径全部走这一个处理器，不分路由：

```go
type AllHandler struct{}
func (h AllHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("所有地址都进这里"))
}
// 不管访问 /test /abc 全部进入AllHandler
http.ListenAndServe(":8080", AllHandler{})
```

### 客户端

```go
//1. 创建请求对象
req, err := http.NewRequest("POST", "http://127.0.0.1:8080/calc", bytes.NewBuffer(jsonData))
//2. 自定义请求头
req.Header.Set("Content-Type", "application/json")
req.Header.Set("token", "abc123")
//3. 创建客户端
client := &http.Client{
    Timeout: 5 * time.Second, // 全局超时
}
//4. 发送请求
resp, err := client.Do(req)
//5. 必须延迟关闭Body，防止内存泄漏
defer resp.Body.Close()
//6. 读取返回内容
body, _ := io.ReadAll(resp.Body)
```

- 创建请求对象   

`func NewRequest(method, url string, body io.Reader) (*Request, error)`

```go
req, _ := http.NewRequest("POST", "http://127.0.0.1:8080/calc", bytes.NewBuffer(jsonByte))
```

三个入参：

1. **method**：请求方法 `"POST"` / `"GET"` / `"PUT"` 等

2. **url**：目标接口地址

3. **body**：请求体数据流（实现 `io.Reader` 接口）GET / DELETE：不需要请求体，填 `nil`

   POST / PUT 传 JSON / 表单 / 文件：

   - `bytes.Buffer`：传 json 最常用
   - `strings.Reader`：简单字符串
   - `os.File`：上传文件

4. `*http.Request`：请求结构体，可后续添加请求头、Cookie

   `error`：url 解析失败、body 构造失败时返回错误

**GET 请求一般第三个参数填 `nil`（无请求体）。**

1. `bytes.NewBuffer(jsonByte)`

- `jsonByte` 是 `[]byte` 类型，一般是 `json.Marshal` 序列化后的 JSON 二进制数据
- `bytes.NewBuffer(字节切片)` 把 `[]byte` 包装成一个 **Buffer**，Buffer 实现了 `io.Reader`
- NewRequest 第三个参数只接收 io.Reader，不能直接塞 `[]byte`，所以必须用 Buffer 包装

```go
json.NewEncoder(w).Encode(user)
	if err != nil {
		http.Error(w, "json编码失败", http.StatusInternalServerError)
		return
	}
//等价于
data, err := json.Marshal(user)
if err != nil { ... }
w.Write(data)
```

二、各参数含义

1. w io.Writer

`NewEncoder` 接收一个实现 `io.Writer` 接口的对象，最常用：

- `http.ResponseWriter`（接口，HTTP 返回数据必备）
- `os.File`（写入本地文件）
- `bytes.Buffer`（缓存 JSON 字符串）

2. user

任意**可序列化**变量：结构体、map、切片、基础类型。

结构体需要导出字段（首字母大写），配合 `json` 标签自定义 key。

```go
package main

import (
	"encoding/json"
	"net/http"
)

// 用户结构体，字段大写才能序列化
type User struct {
	ID   int    `json:"id"`   // json标签自定义输出key
	Name string `json:"name"`
}

func handler(w http.ResponseWriter, r *http.Request) {
	// 1. 设置响应头：告诉客户端返回JSON
	w.Header().Set("Content-Type", "application/json;charset=utf-8")

	user := User{
		ID:   1,
		Name: "张三",
	}

	// 核心语句：编码user并写入http响应
	err := json.NewEncoder(w).Encode(user)
	if err != nil {
		http.Error(w, "json编码失败", http.StatusInternalServerError)
		return
	}
}

func main() {
	http.HandleFunc("/user", handler)
	http.ListenAndServe(":8080", nil)
}
```

### GET请求

```go
package main

import (
	"fmt"
	"net/http"
	"io"
)

func main() {
	// 1. 构造GET请求，body=nil
	req, err := http.NewRequest("GET", "https://httpbin.org/get", nil)
	if err != nil {
		panic(err)
	}

	// 2. 自定义请求头
	req.Header.Set("User-Agent", "go-client")
	req.Header.Set("token", "abc123")

	// 3. 创建客户端发送请求
	client := &http.Client{}
    // 发送构造好的req请求，得到响应resp
	resp, err := client.Do(req)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close() // 必须关闭响应体body，防止资源泄漏

	// 4. 读取响应
	data, _ := io.ReadAll(resp.Body)
	fmt.Println(string(data))
}
```

```go
req.Header.Set(key,value)
```

HTTP 请求分为两大部分：

1. **请求行**：`POST /api/login HTTP/1.1`（请求方式、地址(url)、协议）
2. **请求头 Headers**：一堆 `key: value` 键值对，**附加给服务器的附加信息**
3. 请求体 Body：POST 上传的 JSON、表单数据

`req.Header`：是请求头的存储容器，类型 `http.Header`（本质 map）

`.Set(key, val)`：设置头部，同一个 key 多次设置会覆盖旧值

```go
// 告诉服务器：我发送的数据是json格式
req.Header.Set("Content-Type", "application/json")
// 告诉服务器：我能接受返回json
req.Header.Set("Accept", "application/json")
```

```go
// 创建http客户端
client := &http.Client{}
// 发送构造好的req请求，得到响应resp
resp, err := client.Do(req)
if err != nil {
	panic(err)
}
// 延迟关闭响应体
defer resp.Body.Close()
```

1. `client := &http.Client{}` 客户端是什么？

`http.Client` = HTTP 浏览器 / 请求工具，专门用来发送网络请求、接收服务器返回数据。

- `http.NewRequest` 只是**搭好了请求数据包**，只是数据结构，不会发网；
- 必须靠 `client.Do(req)` 把这个数据包通过网络发给远程服务器。

2. `resp, err := client.Do(req)`

- 输入：我们前面构造好的 `req` 请求对象
- 返回两个值：
  1. `resp *http.Response`：服务器返回的完整响应对象（状态码、响应头、返回数据都在这里）
  2. `err error`：网络层面错误（断网、域名不存在、超时、链接失败等）
- if err 判断：如果网络出错，直接崩溃打印错误，不再往下走。

3. 为什么必须写 `defer resp.Body.Close()`？

1）resp.Body 是什么？

服务器返回的正文数据流（io.ReadCloser 接口），里面存接口返回的 json / 文本。

它本质是**操作系统的 TCP 网络连接资源**。

2）不关闭会发生什么？资源泄漏

Go 的 HTTP 客户端底层会复用 TCP 连接（长连接），如果每次请求用完不调用 `Close()`：

1. 操作系统不会释放这条网络连接；
2. 大量请求后，机器可用网络文件句柄被占满；
3. 后续发送请求直接卡死、报错、程序崩溃。

3）defer 作用

`defer`：**函数结束前最后一刻执行**。

哪怕后面代码报错、return，`resp.Body.Close()` 也一定会执行，保证连接一定释放，不会漏关。

> 固定规范：只要拿到 resp，立刻写 `defer resp.Body.Close()`。

`data, _ := io.ReadAll(resp.Body)`

`io.ReadAll(r io.Reader)`：**读取一个数据流里所有内容，全部读到内存字节切片中返回**。

- 参数：`resp.Body` 是数据流（io.Reader）
- 返回：`[]byte` 字节切片（二进制原始数据）+ error


## net(TCP)

#### 服务端关键函数

```
net.Listen("tcp", 地址字符串)
```

监听 TCP 端口，返回监听器 `net.Listener`

`listener, err := net.Listen("tcp", "127.0.0.1:8888")`

```
listener.Accept()
```

阻塞等待客户端接入，返回单个客户端连接 `net.Conn`

```
conn.Read([]byte)
```

从连接读取字节流，返回读到的字节长度 + 错误。

```
conn.Write([]byte)
```

向客户端发送字节数据。

```
conn.Close()
```

关闭 TCP 连接。

```go
package main

import (
	"fmt"
	"net"
)

// 处理单个客户端连接
func handleClient(conn net.Conn) {
	// 函数结束自动关闭连接
	defer conn.Close()
	fmt.Printf("客户端已接入：%s\n", conn.RemoteAddr())

	// 缓冲区，存放读取的数据
	buf := make([]byte, 1024)
	// 循环持续读取客户端消息
	for {
		n, err := conn.Read(buf)//把数据读进buf里，返回n int：本次真正读到了多少个有效字节，err error：读取是否出错
		if err != nil {
			fmt.Println("客户端断开连接")
			return
		}
		// n：实际读到的字节数
		recvStr := string(buf[:n])
		fmt.Printf("收到客户端消息：%s\n", recvStr)

		// 回复数据给客户端
		sendStr := "服务端已收到：" + recvStr
		conn.Write([]byte(sendStr))
	}
}

func main() {
	// 1. 监听tcp端口
	listener, err := net.Listen("tcp", "127.0.0.1:8888")
	if err != nil {
		fmt.Println("监听失败：", err)
		return
	}
	defer listener.Close()
	fmt.Println("TCP服务端启动成功，监听 8888 端口")

	// 循环等待客户端连接
	for {
		conn, err := listener.Accept()
		if err != nil {
			fmt.Println("接收客户端失败：", err)
			continue
		}
		// 每一个客户端单独goroutine处理，不阻塞其他连接
		go handleClient(conn)
	}
}
```



#### 客户端关键函数

```
net.Dial("tcp", 服务端地址)
```

主动拨号连接服务端，直接拿到 `net.Conn`。

Read/Write/Close 和服务端用法完全一致。

```go
package main

import (
	"fmt"
	"net"
)

func main() {
	// 1. 拨号连接服务端
	conn, err := net.Dial("tcp", "127.0.0.1:8888")
	if err != nil {
		fmt.Println("连接服务端失败：", err)
		return
	}
	defer conn.Close()
	fmt.Println("成功连接服务端")

	// 发送消息
	sendMsg := "Hello TCP Server"
	_, err = conn.Write([]byte(sendMsg))
	if err != nil {
		return
	}

	// 读取服务端回复
	buf := make([]byte, 1024)
	n, err := conn.Read(buf)
	if err != nil {
		return
	}
	fmt.Printf("服务端回复：%s\n", string(buf[:n]))
}
```

### defer

`defer` 用于**延迟执行函数调用**：

被 `defer` 修饰的语句，**不会立刻运行**，会压入一个延迟栈；等到**当前函数即将执行完毕（return 之前）**，才倒序依次执行

defer 的参数，**立即求值**，不是延迟求值

哪怕函数 panic 崩溃，defer 依旧会执行

## defer 经典使用场景

1. 资源释放（最高频）

   - `defer conn.Close()` TCP/UDP 连接关闭
   - `defer file.Close()` 文件关闭
   - `defer rows.Close()` 数据库游标关闭

2. 解锁互斥锁

   ```
   mu.Lock()
   defer mu.Unlock()
   ```

3. 收尾打印、日志记录

   函数结束自动打印耗时、退出标记。

不管 `defer` 写在循环外还是循环内，**执行时机永远是「它所在的函数 return 之前」**，不会循环中途执行；

循环内写 defer，只是重复往同一个函数的延迟栈里不断追加调用，不会覆盖旧的；

网络连接、文件句柄这类资源释放，绝对不能在外层循环注册 defer，要放到每个独立处理函数内部

`conn` 是网络连接对象，`conn.RemoteAddr()` 返回类型是 **net.Addr** 接口类型，代表对方客户端的地址信息（IP + 端口）。

##### bufio按行读取

```go
for {
	scanner := bufio.NewScanner(coon)
    for scanner.Scan() {
        line := scanner.Text()
        fmt.Printf("收到: %s", line)
        fmt.Fprintf(coon, "Echo: %s\n", line)  // 原样写回
    }
    if err := scanner.Err(); err != nil {
        fmt.Println("读错误:", err)
    }
```

`conn.Read` 处理字符串更省心，专门做文本交互。

## 1. scanner := bufio.NewScanner(conn)

```
scanner := bufio.NewScanner(conn)
```

1. `bufio.Scanner` 是 Go 标准库专门用来**按行、按分隔符读取数据流**的工具
2. 入参 `conn` 实现了 `io.Reader` 接口，TCP 连接可以当作流输入源
3. 内部自带缓冲区，自动缓存网络数据，自动识别换行符 `\n` 切分每一条消息
4. 每次外层循环都会新建一个 Scanner（连接断开 Scanner 失效，重建重试）

## 2. 内层 for scanner.Scan ()

```
for scanner.Scan() {
```

### scanner.Scan () 执行逻辑

1. 阻塞等待网络数据；
2. 持续读取字节，直到读到换行符 `\n`，把一整行内容缓存；
3. 返回布尔值：
   - `true`：成功读到完整一行，进入循环体拿数据；
   - `false`：读取结束 / 出错，跳出内层循环。

### 两个退出场景

1. 客户端正常关闭连接：Scan 返回 false；
2. 网络崩溃、读写异常：Scan 返回 false。

## 3. line := scanner.Text()

```
line := scanner.Text()
```

- `scanner.Text()`：取出刚才 Scan 读到的**整行字符串**，并且**自动去掉末尾的换行 `\n`**
- 对比原生 Read：不用自己开辟 buf、不用手动截取 `buf[:n]`、不用处理换行脏字符，代码简洁很多

## 4. fmt.Fprintf(conn, "Echo: %s\n", line)

```
fmt.Fprintf(conn, "Echo: %s\n", line)
```

1. `Fprintf` = File Printf，第一个参数是**输出写入对象**
2. `conn` 实现了 `io.Writer`，可以直接当作写入目标，等价于 `conn.Write([]byte(字符串))`
3. 结尾手动加 `\n`：因为客户端大概率也是用 Scanner 读取，Scanner 依靠换行判断一条消息边界，不加换行对方 Scanner 不会结束一行读取。

## 5. if err := scanner.Err(); err != nil

```
if err := scanner.Err(); err != nil {
    fmt.Println("读错误:", err)
}
```

### 关键知识点

`scanner.Scan()` 返回 false 分两种情况：

1. 正常 EOF（客户端正常关闭）：`scanner.Err()` 返回 `nil`，属于正常断开；
2. 真正网络错误（断网、重置连接）：`scanner.Err()` 会拿到真实错误信息。

必须调用 `scanner.Err()` 判断区分是正常下线还是异常崩溃。

### scanner 身上三个最常用方法

1. scanner.Scan()

   尝试读取下一行数据，返回 

   ```
   bool
   ```

- true：读到完整一行，可以取内容
- false：读完 / 出错，停止读取

1. **scanner.Text()**

   只有 Scan 返回 true 时才能调用，拿到本次读到的**字符串**，自动剔除末尾换行符。

2. **scanner.Err()**

   Scan 返回 false 后调用，排查是不是网络故障；正常关闭的话 err 是 nil。

   **一个 TCP 连接只初始化一次 Scanner，写在循环外面是标准正确写法；不能放到循环内部反复 New，会造成数据流截断、读取错乱。**

   ```go
   scanner := bufio.NewScanner(c.Conn)
       for scanner.Scan() {
           msg := scanner.Text()
           room.Broadcast(c.Name, msg)
       }
   } 
   ```
   
   
   
   ## Go TCP 服务端优雅退出方案
   
   优雅退出含义：
   
   1. 停止接收新客户端连接
   2. 等已连接的客户端处理完当前业务，再关闭连接
   3. 释放监听端口、资源，程序平稳结束，不强制杀死进程
   4. 捕获 `Ctrl+C` 终止信号

```go
package main

import (
	"bufio"
	"fmt"
	"net"
	"os"
	"os/signal"
	"sync"
	"syscall"
)

var (
	listener net.Listener
	// 记录当前活跃连接数量
	connWg sync.WaitGroup
	// 关闭信号通道
	shutdownChan = make(chan struct{})
)

// 处理单个客户端
func handleClient(conn net.Conn) {
	connWg.Add(1)
	defer func() {
		conn.Close()
		connWg.Done()
		fmt.Println("一个客户端连接已关闭")
	}()

	scanner := bufio.NewScanner(conn)
	for {
		// 多路监听：退出信号 / 客户端消息
		select {
		case <-shutdownChan:
			fmt.Println("收到服务关闭指令，断开此客户端")
			return
		default:
		}

		if !scanner.Scan() {
			break
		}
		msg := scanner.Text()
		fmt.Printf("收到客户端消息：%s\n", msg)
		// 回显
		_, err := fmt.Fprintf(conn, "回执：%s\n", msg)
		if err != nil {
			return
		}
	}
	if err := scanner.Err(); err != nil {
		fmt.Println("客户端读取异常：", err)
	}
}

func main() {
	var err error
	listener, err = net.Listen("tcp", "0.0.0.0:8888")
	if err != nil {
		fmt.Println("监听失败", err)
		return
	}
	defer listener.Close()
	fmt.Println("TCP服务启动 :8888，Ctrl+C 优雅关闭")

	// 开启协程捕获系统信号（Ctrl+C、终止信号）
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

	// 协程处理关闭逻辑
	go func() {
		<-sigChan
		fmt.Println("\n开始执行优雅退出...")

		// 1. 关闭监听器，阻止新客户端接入
		_ = listener.Close()

		// 2. 广播关闭信号给所有客户端协程
		close(shutdownChan)

		// 3. 等待所有活跃连接全部处理完毕、关闭
		connWg.Wait()
		fmt.Println("所有连接清理完毕，服务退出")
		os.Exit(0)
	}()

	// 循环接收客户端
	for {
		conn, err := listener.Accept()
		if err != nil {
			// 监听器关闭后，Accept会立刻报错，跳出循环
			break
		}
		fmt.Printf("新客户端接入：%s\n", conn.RemoteAddr())
		go handleClient(conn)
	}

	// 等待所有连接收尾
	connWg.Wait()
	fmt.Println("服务正常结束")
}
```

## 二、核心组件分步讲解

### 1. 信号捕获 `signal.Notify`

```
sigChan := make(chan os.Signal,1)
signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
```

- `SIGINT`：键盘 `Ctrl+C`

- ```
  SIGTERM
  ```

  ：容器 / 系统下发正常终止指令

  

  捕获信号后不走暴力杀进程，手动执行关闭流程。

### 2. 关闭监听，拒绝新连接

```
listener.Close()
```

关闭 Listener 后，`listener.Accept()` 马上返回错误，主循环停止接收新客户端。

### 3. sync.WaitGroup 等待所有连接释放

- 每来一个客户端：`connWg.Add(1)`
- 每个客户端退出时：`defer connWg.Done()`
- 关闭阶段：`connWg.Wait()` 阻塞，直到所有连接全部关闭才往下走

### 4. shutdownChan 广播退出指令

`close(shutdownChan)` 后，所有 handleClient 里的`select`能立刻感知关闭，不再等待新数据，主动断开连接。

### 5. defer listener.Close () 兜底

就算程序意外 panic，也能释放端口。

### close

nil channel → close 崩溃；

非 nil channel，只能 close 一次，多次崩溃；

nil 接口实例调用任意方法 → 空指针崩溃。

```go
var listener net.Listener // nil
_ = listener.Close() // panic: nil pointer dereference
	var ch1 chan struct{}
	// close(ch1) // 打开就panic，nil通道不能关
	ch2 := make(chan struct{})
	close(ch2)
	// close(ch2) // 第二次关闭也panic
	fmt.Println("ok")
```

### `fmt.Sprintf("来自客户端%d的消息", id)`

作用：格式化拼接字符串

- `%d` 是数字占位符，会把后面的变量 `id` 填进去
- 返回拼接好的完整字符串，只存到内存，**不会打印、不会发送网络**

`n, err := fmt.Fprintf(conn, "%s\n", msg)`

#### fmt.Fprintf (输出对象，格式，参数)

和 `fmt.Printf` 逻辑几乎一样，区别：

- `Printf`：输出到控制台标准输出
- `Fprintf`：输出到任意实现 `io.Writer` 接口的对象

即printf是将内容输出到控制台，而Fprintf是将内容输出到实现 `io.Writer` 接口的对象

#### time.NewTicker

### `time.NewTicker(2 * time.Second)`

创建一个**定时触发器（计时器）**

- 间隔固定 2 秒
- 它自带一个通道 `ticker.C`，每到 2 秒就会往通道塞一个时间信号

```
ticker := time.NewTicker(2 * time.Second)
```

后续 `for range ticker.C` 就是每 2 秒循环执行一次里面发消息的代码。

### `defer ticker.Stop()`

`ticker.Stop()` 作用：关闭计时器，停止它持续往通道发信号、释放后台资源。

### `for range 通道` 的固定语法规则

`for range ch` 会持续从通道读取数据：

1. 通道里**没数据** → 循环阻塞等待，不占用 CPU；
2. 通道**收到一条数据** → range 取出数据，执行一次循环体；
3. 通道被 close → range 循环自动彻底退出。

```go
func newClient(id int) {
    // ...连接成功
    ticker := time.NewTicker(2 * time.Second)
    defer ticker.Stop() // 函数退出必关计时器
    // 每2秒触发一次循环
    for range ticker.C {
        // 发送消息给服务端
    }
}
```

#### 阻塞主线程

**select {}（最简永久阻塞）**

```go
func main() {
	// 同时开3个客户端
	for i := 1; i <= 3; i++ {
		go newClient(i)
	}
	// 防止主协程退出，阻塞等待
	select {}
}	
```

`select {}` 是一个空的无分支 select，它会**永久阻塞当前 goroutine（主线程）一动不动**，主线程停住不结束进程，三个客户端协程才能正常持续运行。

2.空select特性

- `select{}` 没有任何 case，没有任何可以就绪的通道事件；

- Go 语法规定：无 case 空 select = 永久阻塞；
- 唯一能打破阻塞的方式：外部强制杀掉进程（关闭终端、kill 程序）。

**用 waitGroup 等待所有客户端结束（优雅等待）**

如果希望客户端全部断开后程序自动退出，可以用 sync.WaitGroup 替代 select {}：

```go
var wg sync.WaitGroup
func newClient(id int, wg *sync.WaitGroup) {
	defer wg.Done() // 函数结束计数减一
	// 原有连接、收发逻辑
}
func main() {
	var wg sync.WaitGroup
	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go newClient(i, &wg)
	}
	wg.Wait() // 阻塞，直到所有wg.Done执行完毕
	fmt.Println("所有客户端全部退出，程序结束")
}
```

### 排序

## 一、基础慢速排序 O (n²)（刷题手写）

### 1. 选择排序

逻辑：每轮从未排序区间选出最小值，交换到区间头部

```
func selectSort(arr []int) {
	n := len(arr)
	for i := 0; i < n; i++ {
		minIdx := i
		// 查找最小值下标
		for j := i; j < n; j++ {
			if arr[j] < arr[minIdx] {
				minIdx = j
			}
		}
		// Go并行交换，无需临时变量
		arr[i], arr[minIdx] = arr[minIdx], arr[i]
	}
}
```

特性：

- 最好 / 平均 / 最坏复杂度：O(n2)
- 交换次数少；**不稳定排序**

### 2. 冒泡排序

逻辑：相邻元素两两对比，大数向后浮动，末尾逐步有序

```
func bubbleSort(arr []int) {
	n := len(arr)
	for i := 0; i < n-1; i++ {
		isSorted := true
		// 末尾i个已有序，不用遍历
		for j := 0; j < n-1-i; j++ {
			if arr[j] > arr[j+1] {
				arr[j], arr[j+1] = arr[j+1], arr[j]
				isSorted = false
			}
		}
		// 全程无交换，数组已有序，提前退出
		if isSorted {
			break
		}
	}
}
```

特性：

- 最好（完全有序）：O(n)
- 平均 / 最坏：O(n2)
- **稳定排序**

### 3. 插入排序

逻辑：划分有序区、无序区；逐个取出无序元素插入有序区对应位置

```
func insertSort(arr []int) {
	n := len(arr)
	// 第一个元素默认有序，从第二个开始遍历
	for i := 1; i < n; i++ {
		temp := arr[i]
		j := i - 1
		// 大于temp的元素整体后移
		for ; j >= 0 && arr[j] > temp; j-- {
			arr[j+1] = arr[j]
		}
		arr[j+1] = temp
	}
}
```

特性：

- 近乎有序数组速度极快，最好 O(n)
- 平均 / 最坏 O(n2)
- **稳定排序**

## 二、高效排序 O (nlogn)（大数据场景）

### 1. 快速排序（分治思想）

```
func quickSort(arr []int) {
	if len(arr) <= 1 {
		return
	}
	pivot := arr[0]
	var left, right []int
	// 小于基准放左，大于等于放右
	for _, val := range arr[1:] {
		if val < pivot {
			left = append(left, val)
		} else {
			right = append(right, val)
		}
	}
	quickSort(left)
	quickSort(right)
	// 合并结果覆盖原切片
	copy(arr, append(append(left, pivot), right...))
}
```

特性：

- 平均 O(nlogn)；极端逆序退化 O(n2)
- 不稳定；工程最常用

### 2. 归并排序

稳定排序，拆分两半分别排序后合并；需要额外内存

- 复杂度稳定全程 O(nlogn)
- 稳定，适合要求相等元素相对位置不变的场景

## 三、Go 标准库 sort 包（业务开发首选）

### 1. 整型切片升序

```
package main

import (
	"fmt"
	"sort"
)

func main() {
	arr := []int{5, 2, 9, 1, 5, 6}
	sort.Ints(arr)
	fmt.Println(arr) // [1 2 5 5 6 9]
}
```

### 2. 整型切片降序

```
sort.Sort(sort.Reverse(sort.IntSlice(arr)))
```

### 3. 简洁自定义排序（任意类型）

```go
package main

import (
	"fmt"
	"sort"
)

type Student struct {
	name string
	age  int
}

func main() {
	list := []Student{
		{"张三", 18},
		{"李四", 16},
		{"王五", 20},
	}
	// 按年龄升序
	sort.Slice(list, func(i, j int) bool {
		return list[i].age < list[j].age
	})
	fmt.Println(list)
}
```

## sync

## 一、sync.Mutex 普通互斥锁（排他锁）

### 作用

同一时间**只允许一个 goroutine**持有锁，其他 goroutine 阻塞等待；读写互斥，写和写、读和写都会阻塞。

### 方法

```
var mu sync.Mutex

mu.Lock()   // 加锁，拿不到就阻塞
mu.Unlock() // 释放锁
```

### 规范写法（必须 defer 防止死锁）

```
func test() {
    mu.Lock()
    defer mu.Unlock() // 函数退出自动解锁，panic也会释放
    // 操作共享资源
}
```

### 你的聊天室使用场景

1. 普通全局变量、写操作频繁的共享数据；
2. 单个 TCP 连接写锁 `u.wMu sync.Mutex`，防止并发 Write 粘包。

### 错误踩坑

1. `Lock()` 后忘记 `Unlock()` → 死锁；
2. 循环内 `defer Unlock()`，循环没结束不解锁（你之前 finduser 的 bug）；
3. 重复 Lock，同一协程加两次锁直接卡死。

## 二、sync.RWMutex 读写分离锁（推荐读多写少场景）

### 两种锁模式

1. 读锁 RLock () / RUnlock ()

   多个 goroutine 可以同时加读锁，

   读不阻塞读

   ，适合查询在线用户列表；

2. 写锁 Lock () / Unlock ()

   独占锁，加写锁时：所有读、写全部阻塞。

### 适用场景：读多写少

你的 `OnlineMap` 在线用户表：

- 读：所有人查询在线列表、广播遍历用户（高频）
- 写：用户上线、下线、改名（低频）

```
var maplock sync.RWMutex

// 读操作（遍历查询）
maplock.RLock()
for name, u := range OnlineMap {
}
maplock.RUnlock()

// 写操作（新增/删除用户）
maplock.Lock()
OnlineMap[name] = u
maplock.Unlock()
```

### 对比 Mutex

同等查询场景，RWMutex 并发性能远高于普通 Mutex。

## 三、sync.WaitGroup 等待一组协程全部完成

### 作用

主线程等待 N 个 goroutine 全部执行完毕再往下走，用来批量并发任务。

### 三个核心方法

1. `wg.Add(n)`：设置等待任务数量，开启协程前调用；
2. `wg.Done()`：单个协程执行完毕，计数器 - 1；
3. `wg.Wait()`：阻塞，直到计数器归零。

```
func batchSend(users []*User, msg string) {
    var wg sync.WaitGroup
    for _, u := range users {
        wg.Add(1)
        go func(user *User) {
            defer wg.Done()
            user.c <- msg
        }(u)
    }
    wg.Wait() // 等待全部发送完成
}
```

### 坑点

1. `Add` 必须在 goroutine 外面调用，不能放进协程内部；
2. Done 调用次数不能多 / 少，否则 Wait 永久阻塞。

## 四、sync.Once 只执行一次（单例初始化）

无论多少协程并发调用，内部代码**只会执行 1 次**，适合全局初始化、单例创建。

```
var once sync.Once
once.Do(func(){
    // 只会执行一次的逻辑
})
```

## 五、sync.Pool 对象池（缓存临时对象，减少 GC）

### 作用

缓存临时结构体 / 切片，复用内存，减少频繁创建销毁带来 GC 压力；适合高并发临时缓冲区。

### 方法

- `Get()`：取出一个对象，没有则调用 New 创建；
- `Put(x)`：用完放回池缓存。

```
var bufPool = sync.Pool{
    New: func() interface{} {
        // 没有缓存时新建1024字节缓冲区
        return make([]byte, 1024)
    },
}

// 使用
buf := bufPool.Get().([]byte)
// 业务读写逻辑
bufPool.Put(buf) // 归还复用
```

### 特点

Pool 里的对象会被 GC 自动清理，不能存持久数据，只适合临时缓冲区。

## 方法

方法绑定到**指定类型（值 / 指针）**；

方法绑定在**某个类型**（如 `*ChatRoom`）；

任何变量，只要它的类型和方法接收者类型一致，不管这个变量是全局变量、局部变量、还是别的结构体内部的字段，都能调用这套方法；

只要变量的类型和方法绑定的接收者类型匹配，**同包内**就能调用该类型绑定的全部方法；

额外约束：

1. 指针 / 值接收者存在自动转换边界；

2. 小写私有方法跨包无法调用；

3. 类型不匹配则完全不能调用。

4. ### 情况 1：指针接收者 `func (r *ChatRoom) X()`

   只能用 `*ChatRoom` 变量调用；

   纯值变量 `ChatRoom{}` 无法直接调用（自动取地址仅在变量场景生效，字面量例外）。

   ```
   func (r *ChatRoom) test(){}
   
   roomVal := ChatRoom{}
   roomVal.test() // 编译器自动 &roomVal，合法
   
   ChatRoom{}.test() // 字面量，不能取地址，编译报错
   ```

   ### 情况 2：值接收者 `func (r ChatRoom) Y()`

   `ChatRoom` 值、`*ChatRoom` 指针都能调用（指针会自动解引用）。

   - 只要结构体包含 `sync.Mutex / sync.RWMutex`，**所有方法一律使用指针接收者**；Mutex 禁止复制：一旦复制锁，两个锁互相独立，同步失效，并发直接 panic；

   - 值接收者会拷贝锁，造成锁隔离、同步失效、程序崩溃；

   - ### 问题 1：锁完全失效，并发读写 map 直接 panic

     多个协程调用 `Test()`，各自持有自己副本里的独立锁，互相完全看不见：

     协程 A 加了副本 A 的锁，协程 B 可以毫无阻碍地拿到副本 B 的锁，同时操作 `users map`，等于完全没加锁，触发 `concurrent map read and map write`。

     ### 问题 2：复制已上锁的 Mutex，程序直接崩溃

     如果原始结构体的锁已经被别的 goroutine 锁住，此时复制 Mutex 会复制一个**持有状态的锁副本**，Go 运行时检测到复制占用中的锁，直接抛出 fatal 崩溃。

     官方规范：**sync 包下所有同步原语 (Mutex/RWMutex/WaitGroup 等) 都禁止复制**。

   - 指针接收者仅传递地址，不复制锁，全局共用同一把同步锁，并发安全。

     调用时仅传递结构体指针，不会复制 `ChatRoom`、不会复制内部 `mu`；

     所有协程拿到的 `r` 都指向**同一个原始结构体、同一把锁**，锁同步逻辑正常生效。

     ```go
     package main
     
     import (
     	"fmt"
     	"sync"
     )
     
     type Demo struct {
     	mu sync.Mutex
     	x  int
     }
     
     // 值接收者，危险写法
     func (d Demo) Add() {
     	d.mu.Lock()
     	defer d.mu.Unlock()
     	d.x++
     	fmt.Println(d.x)
     }
     
     func main() {
     	d := Demo{}
     	var wg sync.WaitGroup
     	for i := 0; i < 100; i++ {
     		wg.Add(1)
     		go func() {
     			defer wg.Done()
     			d.Add()
     		}()
     	}
     	wg.Wait()
     	fmt.Println("最终x：", d.x) // 永远是0，所有修改都在副本
     }
     ```

     

   ## 3. 第二个关键限制：包访问权限（小写私有仅本包可用）

   即便类型匹配，如果方法是**小写私有**：

   - 当前 `.go` 文件 / 同一个包：随便调用；

   - 其他包：完全看不到、无法调用。

     你代码里 

     ```
     broadcastLocked
     ```

      小写，只能同包内 

     ```
     *ChatRoom
     ```

      调用，外部包哪怕拿到 

     ```
     *ChatRoom
     ```

      也调不了。

     

# IM并发

**Go 原生 map不支持并发读写,同一时间一个协程读、另一个协程写 / 两个协程同时写，直接触发运行时 panic：**

```
fatal error: concurrent map read and map write
```

只有多协程**只读**，无任何修改操作时，map 是安全的。

## 方案 1：sync.Mutex 普通互斥锁（读写均等、写频繁场景）

同一时刻只允许一个协程操作 map，读、写互相阻塞。

### 使用模板

```
package main

import (
	"sync"
)

var (
	onlineMap = make(map[string]*Client)
	mu        sync.Mutex
)

// 写操作：上线、下线、修改key
func onlineAdd(name string, c *Client) {
	mu.Lock()
	defer mu.Unlock()
	onlineMap[name] = c
}

func onlineDel(name string) {
	mu.Lock()
	defer mu.Unlock()
	delete(onlineMap, name)
}

// 读操作：查询、遍历
func getUser(name string) *Client {
	mu.Lock()
	defer mu.Unlock()
	return onlineMap[name]
}
```

### 优缺点

- 优点：简单，不易出错
- 缺点：大量并发查询时互相阻塞，性能差

## 方案 2：sync.RWMutex 读写分离锁（聊天室首选，读多写少）

区分**读锁**和**写锁**：

1. `RLock() / RUnlock()` 读锁：多个协程可同时读，读不阻塞读；

2. ```
   Lock() / Unlock()
   ```

    写锁：独占，持有写锁时所有读写全部阻塞。

   聊天室在线用户表、在线列表查询完全匹配该场景。

### 标准写法

```
var (
	onlineMap = make(map[string]*Client)
	rwMu      sync.RWMutex
)

// 写操作（新增、删除、修改key）用 Lock
func userLogin(name string, c *Client) {
	rwMu.Lock()
	defer rwMu.Unlock()
	onlineMap[name] = c
}

func userLogout(name string) {
	rwMu.Lock()
	defer rwMu.Unlock()
	delete(onlineMap, name)
}

// 读操作（查询、遍历在线列表）用 RLock
func listAllUser() []string {
	rwMu.RLock()
	defer rwMu.RUnlock()

	res := make([]string, 0, len(onlineMap))
	for k := range onlineMap {
		res = append(res, k)
	}
	return res
}

func getClient(name string) *Client {
	rwMu.RLock()
	defer rwMu.RUnlock()
	return onlineMap[name]
}
```

### 对应你代码里的设计解释

```
func (r *ChatRoom) Broadcast(sender *Client, msg string) {
	r.mu.Lock()         // 写锁独占
	defer r.mu.Unlock()
	r.broadcastLocked(msg, sender)
}
// broadcastLocked 内部遍历map，依赖外层已经持有锁，不再重复加锁
```

拆分两层方法目的：减少重复上锁代码，统一锁的管控。

## 方案 3：通道串行化（单协程维护 map，无锁）

所有增删查改请求统一发给一个专用协程，只有这一个协程操作 map，天然不存在并发。

适合对锁性能敏感、读写逻辑复杂的场景。

```
type MapOp struct {
	op    string // get/set/del
	key   string
	val   *Client
	resCh chan *Client
}

var mapCh = make(chan MapOp)
var innerMap = make(map[string]*Client)

func mapWorker() {
	for op := range mapCh {
		switch op.op {
		case "set":
			innerMap[op.key] = op.val
		case "del":
			delete(innerMap, op.key)
		case "get":
			op.resCh <- innerMap[op.key]
		}
	}
}

// 查询封装
func getClient(key string) *Client {
	resCh := make(chan *Client)
	mapCh <- MapOp{op: "get", key: key, resCh: resCh}
	return <-resCh
}
```

### 优点：完全无并发竞争，不用锁

### 缺点：代码繁琐，有通道序列化开销

## 方案 4：第三方并发安全 map（生产高并发）

标准库无实现，开源成熟库：

- ```
  github.com/orcaman/concurrent-map
  ```

  分段锁，把 map 拆分成多个分片，每个分片一把锁，大幅降低锁竞争，百万级并发场景使用。

  简单示例：

```
import "github.com/orcaman/concurrent-map/v2"
var cmap = cmap.New[*Client]()
cmap.Set("小红", &Client{})
c, ok := cmap.Get("小红")
```

## 高频避坑点

1. 锁只包裹 map 操作，不要持有锁做耗时逻辑

   错误：遍历 map 内调用 conn.Write、网络 IO，长时间占锁阻塞其他协程；

   正确：遍历前拷贝一份数据副本，释放锁再处理业务。

```
rwMu.RLock()
tmp := make(map[string]*Client, len(onlineMap))
for k, v := range onlineMap {
	tmp[k] = v
}
rwMu.RUnlock()
// 释放锁后再循环tmp做广播、网络操作
```

1. `defer Unlock` 位置规范

   Lock 后立刻写 defer，防止函数中途 return、panic 导致死锁。

2. 禁止锁拷贝

   `sync.Mutex`/`sync.RWMutex` 是值类型，函数传参不能直接复制锁，要用指针传递。

3. 不要在循环内部 defer 解锁

```
// 错误，defer 函数结束才释放锁，循环卡死
for k := range onlineMap {
	mu.Lock()
	defer mu.Unlock()
}
```

## 非阻塞发送

`// 阻塞发送，有致命缺陷 user.Send <- msg`

如果通道缓冲区满了，这一行代码会**永久阻塞当前广播协程**；

广播协程一旦卡住，后续所有公聊、系统通知全部无法分发，整个聊天室广播功能瘫痪。

### select+default实现非阻塞发送

```go
select {
case user.Send <- msg:
	// 通道有空位，消息成功写入，正常
default:
	// 通道已满/客户端通道已关闭，直接跳过，不阻塞广播循环
}
```

### 通道关闭的情况

如果客户端下线执行 `close(user.Send)`，再执行 `user.Send <- msg` 会直接 panic。

`select` 写入关闭通道同样会触发 panic，优化方案：下线时把用户从 `r.users` 移除，广播循环不会遍历到已关闭通道的客户端，规避 panic。

## scanner

```go
// 根据TCP连接创建Scanner，专门按换行分割读取客户端输入
scanner := bufio.NewScanner(c.Conn)

// 循环：只要成功读到一行文本，就进入循环体
for scanner.Scan() {
	// 去除首尾空格、换行
	msg := strings.TrimSpace(scanner.Text())
	if msg == "" {
		continue // 空消息跳过，不广播
	}
	// 调用聊天室广播，把当前客户端+消息发出去
	c.Room.Broadcast(c, msg)
}
```

## `scanner.Scan()` 工作机制

1. 尝试从底层 `c.Conn`（TCP 连接）读取一行数据；
2. **返回 `true`**：成功读到完整一行，循环继续执行；
3. **返回 `false`**：读取失败 / 连接关闭，循环立刻终止；
4. `scanner.Scan()` 返回 false 后，可以用 `scanner.Err()` 获取具体断开原因（网络错误、超时、客户端主动关闭等）。

## 场景 1：客户端正常在线、持续发消息 → 循环持续运行（阻塞等待，不是死循环）

客户端一直连着，没有断开，此时 `scanner.Scan()` 内部阻塞等待客户端输入，**不占用 CPU**，只是挂起协程，看起来 “卡在循环里”，但不是死循环。

只要客户端不断开连接，这个循环会一直待命等待新消息。

## 场景 2：满足任意一种条件，循环立刻退出

只要下面任意一件事发生，`scanner.Scan()` 返回 `false`，循环结束：

1. **客户端主动关闭 TCP 连接**（客户端退出程序）；
2. **网络断开**：断网、网线拔掉、路由器中断；
3. **服务端设置了读超时**（`c.Conn.SetReadDeadline`），长时间无消息触发超时；
4. **客户端发送非法超长数据**，超过 Scanner 缓冲区限制；
5. 操作系统底层 IO 报错。

**`for scanner.Scan()`是阻塞等待，不是死循环**

**死循环（for {} 空循环）**：无阻塞，疯狂占用 CPU；

**for scanner.Scan()**：无数据时阻塞 IO，goroutine 休眠，几乎不消耗 CPU，属于正常业务等待逻辑。

**循环结束后必须判断错误，区分正常下线 / 异常断开 / 超时踢人：**

```go
// 循环结束后
err := scanner.Err()
if err != nil {
	var netErr net.Error
	if errors.As(err, &netErr) && netErr.Timeout() {
		fmt.Println("客户端超时，执行强踢")
	} else {
		fmt.Println("网络异常断开：", err)
	}
} else {
	fmt.Println("客户端主动关闭连接，正常下线")
}
// 执行下线、关闭通道、从room.users删除用户等清理逻辑
```

## strings.TrimSpace()

来自标准库 `import "strings"`

作用：**删除字符串首尾所有空白类字符**，包含：

1. 空格 ` `
2. 回车 `\r`
3. 换行 `\n`
4. 制表符 `\t`

处理后上面例子变成：`"hello world"`

```
msg := strings.TrimSpace(scanner.Text())
if msg == "" {
    continue
}
```

1. 清除用户误输入的前后空格、换行、回车；
2. 防止用户只敲空格 / 回车发送空消息；
3. 过滤空字符串，`continue` 跳过广播，避免发送无效空白消息。

### 对比两种情况

1. 用户只敲回车：

   ```
   scanner.Text()
   ```

    → 

   ```
   "\r"
   ```

   ```
   TrimSpace
   ```

    后变成空字符串 

   ```
   ""
   ```

   ，直接跳过广播。

2. 用户输入 

   ```
    one 
   ```

   （指令两边带空格）：

   处理后得到 

   ```
   "one"
   ```

   ，才能正常匹配 switch 指令。

   - ```
     TrimSpace
     ```

     只删首尾

     ，中间空格保留；

     ```
     "  hi   im ok  "
     ```

      → 

     ```
     "hi   im ok"
     ```

   - 如果不用这个函数：

     用户输入空格 + 回车会发送空白消息，指令带空格会匹配不到 

     ```
     case "one"
     ```

     ，功能异常。

# new 和 make 完整区别，结合 bytes.Buffer 举例

```go
buf := new(bytes.Buffer) // 你代码里的写法
// 等价于
var buf *bytes.Buffer = &bytes.Buffer{}
```

```go
// make 只能用在 slice、map、chan
s := make([]int, 0)
m := make(map[string]int)
ch := make(chan int)
```

## 2. 核心本质区别

### new

1. 作用：分配一块内存，清零，返回指针
   - 适用：所有类型（基础类型、结构体、自定义类型）
   - 步骤：
     1. 给类型分配内存
     2. 内存全部置零值
     3. 返回该内存地址指针 `*T`
2. 语法：`new(T)`，T 是任意类型
3. 返回值：`*T` 指针

```
p := new(int)
// *p = 0（int零值）

buf := new(bytes.Buffer)
// buf 是 *bytes.Buffer，内部所有字段都是零值，可用
```

### make

1. 作用：只给引用类型（slice/map/chan）分配内存并初始化底层结构，返回值本身（不是指针）
   - 只能三种类型：slice、map、channel
   - 这三种是复合引用类型，光有零值不能直接使用，需要底层数组 / 哈希表 / 缓冲区初始化
2. 语法：`make(T, args)`，必须传长度 / 容量参数
3. 返回值：`T` 类型本身，不是指针

```
// 零值map是nil，不能直接存键值
var m map[string]int
m["a"] = 1 // panic

// make初始化底层哈希表，可以正常使用
m := make(map[string]int)
m["a"] = 1
```

## 3. 关键对比表格

|     特性     |                  new(T)                   |              make(T, ...)               |
| :----------: | :---------------------------------------: | :-------------------------------------: |
|   支持类型   | 全部类型（int、struct、string、slice 等） |        仅 slice、map、chan 三种         |
|    返回值    |                 `*T` 指针                 |          T 类型本身（非指针）           |
|  内存初始化  |            内存全部置**零值**             |   分配底层数据结构并初始化，不只清零    |
|     参数     |            只传类型 `new(int)`            | 类型 + 长度 / 容量 `make([]int, 0, 10)` |
| 能否直接使用 |      结构体、基础类型拿到指针即可用       |   对应三种引用类型必须 make 才能读写    |

## 4. 结合你代码：bytes.Buffer 讲解

`bytes.Buffer` 是**结构体**，不是 slice/map/chan，**不能用 make**，只能用 new。

```
buf := new(bytes.Buffer)
// buf 类型：*bytes.Buffer
// 可以直接调用方法 buf.Write()、buf.String()、Encode(buf)
```

等价写法，效果完全一样：

```
var buf bytes.Buffer  // 栈上分配零值结构体
// 取地址
bufPtr := &buf
```

## 5. 常见易错点

### 易错 1：结构体不能 make

```
buf := make(bytes.Buffer) // 编译报错！make不支持struct
```

### 易错 2：slice 用 new 会拿到空指针 nil，无法操作

```
s := new([]int)
// *s 是 nil 切片，不能 append
append(*s, 1) // 报错
// 正确：make([]int,0)
```

### 易错 3：new (map) 得到 *map，底层依然 nil

```
mp := new(map[string]int)
(*mp)["k"] = 1 // panic nil map
// 必须 make(map[string]int)
```

## 6. 一句话总结

1. **new：通用内存分配器，任何类型都能用，返回指针，只清零；**
2. **make：专用初始化器，只给 slice/map/chan 用，初始化底层结构，返回原值；**
3. 结构体（bytes.Buffer、User）一律用 new 或取地址，不用 make。

# GIN

## 一、Gin 五大核心核心概念详解（引擎/中间件/路由/URL/路径参数）

## 1. 引擎 Engine（gin.Engine）

### 1）是什么

整个 Gin 服务的总控制器、大管家，是程序的核心实例。

```Plain
r := gin.Default()  // r 就是引擎对象，类型 *gin.Engine
```

### 2）底层本质

引擎内部封装了原生 `http.ServeMux` 路由器、中间件链表、路由树、错误恢复逻辑，本质还是基于 Go 标准库 net/http，只是做了高性能路由树优化。

### 3）引擎能干哪些事

1. 管理所有中间件：全局注册 `r.Use(xxx)`
2. 管理所有路由：`r.GET / r.POST / r.Group` 全部挂在引擎上
3. 捕获接口 panic，防止整个服务崩掉（Default 自带 Recovery）
4. 最后调用 `r.Run(":8080")` 监听端口，启动 HTTP 服务

### 4）三种创建方式区别

```go
// 1. 日常开发首选：自带日志中间件 + 崩溃自动恢复
r := gin.Default()
// 2. 纯净裸引擎，啥中间件都没有，需要手动加
r := gin.New()
r.Use(gin.Logger(), gin.Recovery())// 3. 上线生产环境关闭控制台打印
gin.SetMode(gin.ReleaseMode)
r := gin.Default()
```

### 类比

引擎 = 一栋写字楼物业总管理处 中间件 = 保安、门禁、电梯、保洁 路由 = 一个个办公室门牌 请求 = 访客上门办事

## 2. 中间件 Middleware

### 1）定义

请求到达接口真正业务函数之前 / 之后，统一执行的一段拦截逻辑。 Gin 中间件格式固定：`func(c *gin.Context)`，返回 `gin.HandlerFunc`。

### 2）执行核心机制：`c.Next()`

**`c.Next()` 是关键**——它让请求继续往下走（进入你写的 create、renew 等 handler），执行完再回来算耗时、打日志。这就是 Gin 中间件的洋葱模型：

```
请求进来 → MiddleLogger(前半) → 你的handler → MiddleLogger(后半) → 响应出去
```

```go
func LogMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		// ========== 【前置代码】请求进来先执行 ==========
		start := time.Now()
		fmt.Println("1. 进入中间件，计时开始")

		// 关键点：放行！不写这行，后面接口永远不会执行
		c.Next()

		// ========== 【后置代码】接口全部执行完再回来执行 ==========
		fmt.Println("3. 接口执行完毕，回来算耗时")
		cost := time.Since(start)
	}
}
```

配套拦截：`c.Abort()`

```go
//权限不足，想直接终止整条链路
if token无效 {
    c.JSON(401, gin.H{"msg":"未登录"})
    c.Abort() // 终止，不会再执行c.Next()，也不会走后续handler
    return
}
c.Next()
```



3）三大注册范围（非常重要）

1. 全局中间件：`r.Use(LogMiddleware)` 所有请求、所有路由都会经过，适合：日志、跨域、全局崩溃恢复
2. 路由分组中间件

```Plain
adminGroup := r.Group("/admin", AuthMiddleware)
```

1.  只对 `/admin` 下所有接口生效，适合管理员权限校验
2.  单接口局部中间件

```Plain
r.GET("/pay", AuthMiddleware, PayHandler)
```

1.  仅这一个接口走拦截

### 4）拦截不放行：`c.Abort()`

如果 token 非法、无权限，直接终止整条请求链，不再执行后续代码：

```Plain
if token非法 {
    c.JSON(401, gin.H{"msg":"未登录"})
    c.Abort() // 直接截断，必须写return}
c.Next()
```

### 5）常用内置中间件

- `gin.Logger()`：自动打印请求方法、路径、状态码、耗时
- `gin.Recovery()`：接口 panic 自动捕获，返回错误，服务不宕机

### 一句话理解

中间件就是统一切面，不用每个接口重复写日志、鉴权、跨域，抽离出来统一拦截处理。

## 3. 路由 Route

### 1）是什么

URL 地址 和 处理函数 的绑定关系。 浏览器输入一个地址，后端要知道：用哪个函数去处理这个请求，这个映射规则就是路由。

### 2）基础路由写法（RESTful 规范）

```Plain
// 请求方式 + URL路径 + 处理函数
r.GET("/books", ListBooksHandler)
r.POST("/books", CreateBookHandler)
r.PUT("/books/:id", UpdateBookHandler)
r.DELETE("/books/:id", DeleteBookHandler)
```

### 3）路由分组 Group（项目必用，引擎提供能力）

解决大量重复前缀，统一管理、统一加中间件：

```Plain
// 所有接口统一前缀 /books
bookRouter := r.Group("/books"){
    bookRouter.POST("", create)       // POST /books
    bookRouter.GET("", list)          // GET /books
    bookRouter.GET("/:id", detail)    // GET /books/:id}
```

### 4）404 兜底路由

所有没有匹配到的地址统一返回提示：

```Plain
r.NoRoute(func(c *gin.Context) {
    c.JSON(404, gin.H{"msg": "接口不存在"})})
```

### 类比

路由 = 公司门牌表： 前台告诉物业（引擎）：

- 走 `/books` 去图书管理办公室（handler 函数）处理
- 走 `/user` 去用户办公室处理

## 4. URL 统一资源定位符

### 1）完整结构举例

plaintext

```Plain
http://127.0.0.1:8080/books/123?title=Go编程
```

拆分：

1. `http://`：传输协议
2. `127.0.0.1:8080`：服务器 IP + 端口（通过 r.Run 监听）
3. `/books/123`：请求路径 Path（路由匹配的核心部分）
4. `?title=Go编程`：查询参数 Query 参数

### 2）和 Gin 的关系

浏览器通过 HTTP 把完整 URL 发给后端，Gin 引擎只截取路径部分 `/books/123`去匹配路由规则。

### 3）两种参数存在 URL 里

1. 路径上的：`/books/123` → 路径参数（动态参数）
2. 问号后面的：`?title=xxx` → 查询参数 Query

## 5. 路径参数 Path Param（动态参数 :id）

### 1）定义

在路由路径中用 `:变量名` 声明的动态占位符，用来传递可变 ID、编号。

### 2）定义写法

```Plain
// 路由规则：:id 是占位符，可以匹配任意字符串
r.GET("/books/:id", GetBookDetail)
```

可以匹配：

- `/books/abc-uuid`
- `/books/1001`
- `/books/zhangsan`

### 3）代码如何获取：`c.Param("变量名")`

```Plain
func GetBookDetail(c *gin.Context) {// 取出路由里 :id 实际的值
    bookID := c.Param("id")// 拿着id去数据库查询图书}
```

### 4）和 Query 查询参数对比（极易混淆）

#### ① 路径参数（Path Param）

地址：`GET /books/1001` 路由：`/books/:id` 取值：`c.Param("id")` 用途：唯一资源定位，比如查某一本书、某一个用户，REST 规范标准用法。

#### ② 查询参数（Query Param）

地址：`GET /books?page=1&size=10` 取值：`c.Query("page")` / `c.GetQueryInt("page")` 用途：分页、筛选、模糊搜索，不代表唯一资源。

### 5）嵌套多级路径参数

```Plain
// 路由
r.GET("/class/:cid/student/:sid", handler)// 获取
cid := c.Param("cid")
sid := c.Param("sid")
```

### 5. 路径参数（Path Param）

**核心定义**：路径参数是在**`:变量名`****路由路径中通过  定义的动态占位符**，用于传递动态、唯一的资源标识，是 RESTful 接口标准用法。

**核心特点**：

- 定义在路由路径中：`/books/:id`
- 可匹配任意内容：数字、字符串、UUID
- 通过 `c.Param("变量名")` 获取参数值
- 用于定位**唯一资源**（单本图书、单个用户、单条订单）

**路径参数 VS 查询参数（核心区别）**：

- 路径参数：`/books/123` 定位唯一资源，必传、标识资源
- 查询参数：`/books?page=1` 辅助筛选、分页、模糊查询，可选

**通俗类比**：路径参数是「具体房间号」，精准定位资源；查询参数是「附加筛选条件」，用来过滤数据。

# 终极串联：一次请求完整流转（从头到尾走一遍）

1. 浏览器发起请求：`GET http://localhost:8080/books/555`
2. 操作系统通过端口 8080 找到 Gin 引擎 `r`
3. 引擎先执行全局中间件（跨域→日志前置）
4. 引擎路由树匹配 URL 路径 `/books/555`，命中路由规则 `/books/:id`
5. 提取路径参数 `id = "555"`，存入上下文 `c`
6. 执行分组中间件（如果有）
7. 进入最终业务 Handler 函数：`c.Param("id")`拿到编号，查数据库
8. 函数执行完毕，回到中间件后置逻辑，打印耗时日志
9. `c.JSON()` 返回 JSON 给浏览器

# 一句话极简背诵版

1. 引擎：总大管家，管中间件、路由、启动服务
2. 中间件：请求拦截器，统一做日志、鉴权、跨域
3. 路由：URL 地址和处理函数的绑定规则
4. URL：浏览器访问的完整地址，包含路径和参数
5. 路径参数：路由里`:id`动态占位，用来传递资源唯一 ID

## 二、Gin 基础定位与底层类比

### 1. 核心定位

Gin 是基于 Go 标准库 `net/http` 二次封装的高性能 Web API 框架，底层依旧走原生 HTTP，解决原生 http 样板代码冗余、路由简陋、无参数校验、中间件编写繁琐等问题。

- 原生 `net/http`：毛坯房，所有能力手动从零实现
- Gin：精装框架，路由、中间件、参数绑定、统一返回、崩溃恢复全部内置

### 2. 三大核心对象

1. **`gin.Engine`** **引擎**：服务总管理器，管理中间件、路由树、端口启动
2. **`gin.Context`****（简写 c）**：单次请求上下文，获取参数、返回响应、中间件传值核心载体
3. **`gin.HandlerFunc`**：路由处理函数 / 中间件统一格式 `func(c *gin.Context)`

## 二、引擎 Engine 详解

### 1. 三种初始化方式

```go
// 1. 开发最常用：内置日志中间件 + panic自动恢复
r := gin.Default()

// 2. 纯净裸引擎，无任何中间件，手动注册
r := gin.New()
r.Use(gin.Logger(), gin.Recovery())

// 3. 生产发布模式，关闭控制台冗余日志
gin.SetMode(gin.ReleaseMode)
r := gin.Default()
```

### 2. 引擎核心能力

- 全局注册中间件 `r.Use()`
- 注册所有基础路由、分组路由
- 捕获接口运行 panic，避免整个服务宕机
- `r.Run(":8080")` 监听端口启动 HTTP 服务，等价原生 `http.ListenAndServe`

## 三、中间件 Middleware 全解

### 1. 作用

请求到达业务函数**之前 / 之后**统一拦截处理，抽离公共逻辑，避免每个接口重复编写代码。 典型场景：日志耗时统计、跨域处理、Token 权限校验、请求头统一设置。

### 2. 标准模板 & 执行机制（`c.Next()`）

```go
func DemoMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		// 前置逻辑：接口执行前
		start := time.Now()

		c.Next() // 放行，执行后续中间件/真正业务handler

		// 后置逻辑：接口执行完毕后
		cost := time.Since(start)
		fmt.Println("接口耗时：", cost)
	}
}
```

### 3. 三种注册范围

1. **全局中间件**：所有接口生效

```go
r.Use(DemoMiddleware())
```

1. **路由分组中间件**：仅该分组下接口生效（如管理员鉴权）

```go
adminGroup := r.Group("/admin", AuthMiddleware())
```

1. **单接口局部中间件**：只作用单个路由

```go
r.GET("/pay", AuthMiddleware(), PayHandler)
```

### 4. 拦截终止请求 `c.Abort()`

权限不足直接截断请求链，不再执行后续代码：

```go
if token非法 {
    c.JSON(401, gin.H{"msg":"未授权"})
    c.Abort() // 必须调用终止
    return
}
c.Next()
```

### 5. 项目常用内置 / 自定义中间件

1. `gin.Logger()`：自动打印请求基础日志
2. `gin.Recovery()`：panic 捕获，服务不崩溃
3. 自定义跨域中间件：解决前端浏览器跨域报错
4. 自定义耗时日志中间件：记录请求方法、路径、状态码、耗时

#### 跨域中间件完整代码

```go
func CorsMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Header("Access-Control-Allow-Origin", "*")
		c.Header("Access-Control-Allow-Methods", "GET,POST,PUT,DELETE,OPTIONS")
		c.Header("Access-Control-Allow-Headers", "Content-Type,Token")
		if c.Request.Method == "OPTIONS" {
			c.AbortWithStatus(204)
			return
		}
		c.Next()
	}
}
```

## 四、路由 Route、URL、路径参数详解

### 1. 路由定义

路由 = **请求方式 + URL 路径 + 处理函数** 的映射关系，Gin 通过高性能路由树匹配地址。

#### 基础 RESTful 路由注册

```go
r.GET("/books", ListHandler)
r.POST("/books", CreateHandler)
r.PUT("/books/:id", UpdateHandler)
r.DELETE("/books/:id", DeleteHandler)
```

### 2. 路由分组 Group（项目强制规范）

解决路径前缀重复、批量绑定中间件，支持版本分组、模块分组、嵌套分组：

**路由分组的花括号{}必须另起一行**

```go
// 一级：版本分组 /api/v1
apiV1 := r.Group("/api/v1")
{
	// 二级：业务模块分组 /api/v1/books
	bookGroup := apiV1.Group("/books")
	{
		bookGroup.POST("", CreateBook)
		bookGroup.GET("", ListBook)
		bookGroup.GET("/:id", DetailBook)
	}
}
```

### 3. 全局 404 兜底路由

```go
r.NoRoute(func(c *gin.Context) {
	Fail(c, 404, "接口不存在")
})
```

### 4. URL 结构拆分

示例：`http://127.0.0.1:8080/api/v1/books/123?page=1`

1. `http://`：传输协议
2. `127.0.0.1:8080`：IP + 监听端口
3. `/api/v1/books/123`：请求路径（路由匹配核心）
4. `?page=1`：Query 查询参数

```go
// 普通字符串
name := c.Query("name")
// 不存在给默认值
name := c.DefaultQuery("name", "默认书名")

// 数字类型
page, _ := c.GetQueryInt("page")
size, _ := c.GetQueryInt("size")

// 布尔值
isHot, _ := c.GetQueryBool("is_hot")
```

### 5. 路径参数（动态参数 `:id`）

#### 定义方式

路由规则声明占位符：`/books/:id`，可匹配任意字符串、UUID、数字。

#### 获取方式

```go
func GetUser(c *gin.Context) {
    // 取路径里的 :id
    idStr := c.Param("id")
    // 转数字（数据库主键一般uint）
    userID, _ := strconv.Atoi(idStr)
}
```

#### 路径参数 VS Query 查询参数

| 类型     | 地址示例        | 获取方法          | 使用场景                           |
| -------- | --------------- | ----------------- | ---------------------------------- |
| 路径参数 | `/books/1001`   | `c.Param("id")`   | 定位唯一资源（单本图书、单个用户） |
| 查询参数 | `/books?page=1` | `c.Query("page")` | 分页、筛选、模糊搜索               |

#### 多级嵌套路径参数

```go
r.GET("/class/:cid/student/:sid", handler)
cid := c.Param("cid")
sid := c.Param("sid")
```

- 返回值固定是 `string`，数字必须手动转换

- 不存在该参数不会报错，返回空字符串

### 区分容易混淆的 3 种取参

1. `c.Param("id")`：路径参数 `/user/10` → 10
2. `c.Query("name")`：url 查询参数 `/user?id=10&name=xx`
3. `c.ShouldBindJSON(&req)`：post/json 请求体参数

## 五、五大类参数获取语法（高频核心）

### 1. 路径参数

```go
c.Param("id")
```

### 2. URL Query 查询参数

```go
name := c.Query("name")
name := c.DefaultQuery("name", "默认值") // 无参数给默认值
page, _ := c.GetQueryInt("page") // 转为数字
```

### 3. JSON 请求体绑定（搭配 binding 校验，最重要）

#### 结构体 Tag 两大标签区别

1. `json:"title"`：仅控制 JSON 字段与结构体字段映射
2. `binding:"规则"`：参数合法性自动校验，无需手写大量 if 判断

#### binding 常用校验规则

```Plain
required        字段必填，不可省略
min=2           字符串最小长度 / 数字最小值
max=50          字符串最大长度 / 数字最大值
email           邮箱格式校验
oneof=男 女     枚举限定，只能为指定值
gte=18          数字大于等于
```

#### 关键写法说明：`oneof` 与 `required` 组合规则

1. `Sex string `json:"sex" binding:"oneof = 男 女"`
   1. 不传 sex：校验放行（非必填）
   2. 传了 sex：只能是男 / 女，否则报错

*用来实现性别选填功能，要么不填，填了就必须男或者女，但是写了ruquired，必须填*

1. `Sex string `json:"sex" binding:"required,oneof = 男 女"`
   1. 必须传递 sex，且只能为男 / 女（必填 + 枚举双重限制）

#### JSON 绑定代码

`c.ShouldBindJSON(&rep)`

读取前端 POST/PUT 发过来的 JSON 请求体，自动反序列化，把 JSON 字段映射赋值到你定义的结构体变量上，做参数绑定 + 简单校验。

```go
var book Book
err := c.ShouldBindJSON(&book)//绑定前端传来的JSON到book里
if err != nil {
	Fail(c, 400, "参数校验失败："+err.Error())
	return
}
```

#### 同系列其他绑定方法

```go
c.ShouldBindUri(&req)    // 绑定路径参数到结构体
c.ShouldBindQuery(&req)  // 绑定URL查询参数
c.ShouldBind(&req)       // 自动识别参数来源万能绑定
```

### 1. `ShouldBindJSON(&obj)`

- 来源：**请求 Body 里的 JSON**
- 使用场景：POST、PUT 提交 JSON 接口（90% 后端接口用这个）
- 要求：前端请求头必须带 `Content-Type: application/json`

### 2. `ShouldBindQuery(&obj)`

来源：URL 查询参数（?id=1&name=xx）

```
地址：/book?id=1&title=水浒传
```

```go
type BookQuery struct {
	ID    int    `form:"id"`
	Title string `form:"title"`
}
```

### 3. `ShouldBindURI(&obj)`

```
来源：路由路径参数 /book/:id
```

```
路由：r.GET("/book/:id", handler)
```

```go
type UriParam struct {
	ID int `uri:"id"`
}
```

### 4. `ShouldBind(&obj)`（万能自动匹配）

自动判断来源：

先看 Body，再看 Query，再看路由 URI，自动绑定。

一般不推荐，可读性差，明确场景就用对应方法。

### 4. Form 表单参数

```go
username := c.PostForm("username")
```

### 5. 上传文件（拓展）

```go
file, _ := c.FormFile("file")
c.SaveUploadedFile(file, "./"+file.Filename)
```

```go
// 上传单个文件
func UploadFile(c *gin.Context) {
	// 获取表单中名为file的文件
	file, err := c.FormFile("file")
	if err != nil {
		c.JSON(400, gin.H{"msg": "未上传文件"})
		return
	}

	// 保存到本地目录，file.Filename是原始文件名
	savePath := "./upload/" + file.Filename
	err = c.SaveUploadedFile(file, savePath)
	if err != nil {
		c.JSON(500, gin.H{"msg": "保存失败"})
		return
	}

	c.JSON(200, gin.H{
		"msg":  "上传成功",
		"path": savePath,
	})
}
```



## 六、上下文 Context 常用操作

### 1. 同一次请求内存取值（中间件向 Handler 传参）

```go
// 存入
c.Set("userId", 1001)

// 取出
uid, exist := c.Get("userId")
if exist {
    // 类型断言使用
}
```

### 2. 获取请求基础信息

```go
c.ClientIP()          // 客户端IP
c.Request.Method     // 请求方法 GET/POST
c.GetHeader("Token")  // 获取请求头
c.Writer.Status()    // 获取响应状态码
```

## 七、响应返回全套语法

### 1. JSON 返回（项目统一使用）

```go
// 1. 直接返回map gin.H 等价 map[string]any
c.JSON(200, gin.H{
        "code": 0,
        "msg":  "success",
        "data": bookData,
})

// 2. 返回自定义结构体（推荐，格式严格）
type Resp struct {
        Code int         `json:"code"`
        Msg  string      `json:"msg"`
        Data interface{} `json:"data"`
}
c.JSON(200, Resp{0, "成功", book})

// 封装成工具函数（你之前写的success/fail）
func success(c *gin.Context, data any) {
        c.JSON(200, Resp{0, "success", data})
}
func fail(c *gin.Context, code int, msg string) {
        c.JSON(200, Resp{code, msg, nil})
}
// 调用
success(c, bookList)
fail(c, 404, "图书不存在")
```

### 2. 封装全局统一返回函数（脚手架标配）

```go
// Success 成功返回
func Success(c *gin.Context, data any) {
	c.JSON(200, Response{0, "success", data})
}

// Fail 错误返回
func Fail(c *gin.Context, code int, msg string) {
	c.JSON(200, Response{code, msg, nil})
}

// 调用
Success(c, bookData)
Fail(c, 404, "图书不存在")
```

### 3. 其他返回方式

```go
c.String(200, "纯文本内容")                // 返回字符串
c.Redirect(302, "https://baidu.com")     // 重定向跳转
c.File("./test.txt")                     // 返回文件下载
c.Header("Token", "xxx")                  // 设置响应头
c.Header("Access-Control-Allow-Origin", "*") // 设置响应头
```

## 八、Gin 脚手架完整规范结构（可直接运行）

### 整体分层

1. 统一返回结构体 + Success/Fail 封装
2. 自定义中间件层：日志中间件、跨域中间件
3. Model 模型层：结构体 + json/binding 标签参数校验
4. Handler 业务层：单个接口独立函数
5. Router 路由层：版本分组 + 模块分组统一注册
6. 入口 main：引擎初始化→注册全局中间件→注册路由→启动服务

### 脚手架内置能力清单

- 路由版本分组 `/api/v1` + 模块分组
- 全局固定格式 JSON 返回
- 前端联调跨域 CORS
- 自定义请求耗时日志打印
- binding 全自动参数校验
- 全局 404 兜底、panic 自动恢复
- RESTful 图书 CRUD 完整示例接口

## 九、高频语法速查表

| 语法                             | 功能说明                   |
| -------------------------------- | -------------------------- |
| `gin.Default()`                  | 创建带日志和崩溃恢复的引擎 |
| `r.Use(中间件)`                  | 注册全局中间件             |
| `r.Group("/prefix")`             | 路由分组管理               |
| `c.Param("id")`                  | 获取路径动态参数           |
| `c.Query("key")`                 | 获取 URL 查询参数          |
| `c.ShouldBindJSON(&obj)`         | JSON 绑定 + 结构体参数校验 |
| `binding:"required,oneof=男 女"` | 参数校验规则组合           |
| `c.Next()`                       | 中间件放行执行后续逻辑     |
| `c.Abort()`                      | 终止请求链路               |
| `c.JSON(200, obj)`               | 返回 JSON 响应             |
| `Success(c, data)`               | 封装好的统一成功返回       |
| `r.Run(":8080")`                 | 启动 HTTP 服务             |

## 十、请求完整执行流转（最终总结）

1. 客户端发起 HTTP 请求 → 操作系统根据端口找到 Gin 引擎
2. 引擎执行**全局中间件**（跨域 → 日志前置计时）
3. 引擎路由树匹配 URL 路径，命中对应路由规则，提取路径参数存入上下文 `c`
4. 执行路由分组绑定的中间件（如有）
5. 进入业务 Handler：解析参数 → binding 校验 → 执行业务逻辑
6. 通过 `Success/Fail` 返回 JSON 数据给客户端
7. 回到中间件后置逻辑，打印请求耗时、状态码日志
8. 一次请求闭环完成

### 十一.c *gin.context

- `c.Request`

```go
c.Request.Method       // 请求方法
c.Request.URL.Path     // 请求路径
c.Request.Header       // 请求头全部内容
c.Request.Body         // 请求体
c.ClientIP()           // 客户端IP（Gin封装好的，更常用）
```

### 十二.gin.DefaultWriter.Write([]byte())

### ① `gin.DefaultWriter`

Gin 默认输出写入器，默认指向**控制台标准输出（os.Stdout）**

等价直接 `fmt.Println`，区别：

- `fmt.Println`：直接打印到控制台
- `gin.DefaultWriter`：Gin 统一日志输出口，可以全局重定向到文件、日志库，更规范

### ② `.Write([]byte("xxx"))`

`Write` 要求传入字节切片 `[]byte`，所以必须把字符串强转字节数组。

# MySQL 



## 1\. 基础概念

1. 数据库（Database）：多个数据表集合

2. 数据表（Table）：行（记录）\+列（字段）

3. 字段：列名\+数据类型\+约束

4. SQL 不区分大小写，关键字建议大写，语句结尾必须加 `;`

## 2\. 数据库操作 DDL

### 2\.1 查看所有数据库

```sql
SHOW DATABASES;
```

### 2\.2 创建数据库（推荐规范写法）

```sql
CREATE DATABASE IF NOT EXISTS test_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

- `utf8mb4`：完整UTF8编码，支持emoji表情，生产优先使用

- `IF NOT EXISTS`：避免重复创建报错

### 2\.3 切换使用数据库

```sql
USE test_db;
```

### 2\.4 删除数据库

```sql
DROP DATABASE IF EXISTS test_db;
```

### 2\.5 查看当前所在数据库

```sql
SELECT DATABASE();
```

## 3\. 数据表操作 DDL

### 3\.1 查看当前库所有表

```sql
SHOW TABLES;
```

### 3\.2 创建表标准语法

```sql
CREATE TABLE IF NOT EXISTS 表名 (
    字段名1 类型 约束,
    字段名2 类型 约束,
    ...
    表级约束
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 示例用户建表语句

```sql
CREATE TABLE `user` (
  id INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键自增ID',
  username VARCHAR(50) NOT NULL UNIQUE COMMENT '用户名唯一非空',
  password VARCHAR(100) NOT NULL COMMENT '密码',
  age TINYINT DEFAULT 18 COMMENT '年龄默认18',
  create_time DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间默认当前时间',
  update_time DATETIME ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时自动更新时间'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

COMMENT 是 MySQL 的关键字，它在列定义中用来给列添加注释。  
但是 COMMENT 后面必须跟一个字符串字面量，比如 COMMENT '注释内容'。

```go
//给某个列加注释
CREATE TABLE booklist (
    id INT PRIMARY KEY COMMENT 'id',
    title VARCHAR(50),
    author VARCHAR(50),
    year INT
);
//给整张表加注释
CREATE TABLE booklist (
    id INT PRIMARY KEY,
    title VARCHAR(50),
    author VARCHAR(50),
    year INT
) COMMENT='书籍列表';

```



#### 常用字段类型

1. 数值类型

- `TINYINT`：\-128\~127，用于年龄、状态标记

- `INT`：常规整数，主键首选

- `DECIMAL(m,n)`：定点小数，金额存储如 `DECIMAL(10,2)`

2. 字符串类型

- `VARCHAR(n)`：可变长度字符串，日常最常用

- `CHAR(n)`：固定长度，身份证、手机号等定长数据

- `TEXT`：大文本内容存储

3. 日期时间类型

- `DATE`：仅年月日

- `DATETIME`：年月日时分秒

- `TIMESTAMP`：时间戳

- `CURRENT_TIMESTAMP`：数据库当前时间

#### 六大核心约束

1. `PRIMARY KEY` 主键：唯一且非空，单表仅一个

2. `AUTO_INCREMENT` 自增：仅可用于INT类型主键

3. `NOT NULL` 非空约束

4. `DEFAULT` 默认值

5. `UNIQUE` 唯一约束（允许一个NULL值）

6. `FOREIGN KEY` 外键：InnoDB引擎支持，表关联使用

### 3\.3 查看表结构

```sql
DESC user;
-- 查看完整建表语句
SHOW CREATE TABLE user;
```

### 3\.4 修改表 ALTER 语句

```sql
-- 新增字段
ALTER TABLE user ADD email VARCHAR(100);

-- 修改字段名
ALTER TABLE user RENAME email to new_email;

-- 修改字段类型
ALTER TABLE user MODIFY email VARCHAR(120);

-- 修改字段名+类型
ALTER TABLE user CHANGE email user_email VARCHAR(120);

-- 删除字段
ALTER TABLE user DROP COLUMN user_email;

-- 修改表名
ALTER TABLE `user` RENAME TO `sys_user`;
```

在 MySQL 中：

- 反引号  `` `  用来引用表名、列名、数据库名等标识符。
- 单引号 `'` 只能用来引用字符串值，比如 '图书数据' 是一个字符串。

### 3\.5 删除数据表

```sql
DROP TABLE IF EXISTS sys_user;
```

## 4\. 数据增删改查 DML（核心）

### 4\.1 插入 INSERT

```sql
-- 全字段插入
INSERT INTO user VALUES (NULL, 'zhangsan', '123456', 20, NOW(), NULL);

-- 指定字段插入（推荐）
INSERT INTO user(username,password,age) VALUES ('lisi','666666',22);

-- 批量插入
INSERT INTO user(username,password)
VALUES
('wangwu','111'),
('zhaoliu','222');
```

### 4\.2 查询 SELECT

#### 基础查询

```sql
SELECT * FROM user;
SELECT id,username,age FROM user;
-- 字段别名
SELECT id AS 编号,username 姓名 FROM user;
-- 去重
SELECT DISTINCT age FROM user;
```

#### WHERE 条件筛选

运算符：`= > < >= <= != <> AND OR NOT LIKE IN IS NULL`

 优先级：NOT>AND>OR

正择表达式：`·`任意一个字符；`^`开头；`$`结尾；`[abc]`其中任意一个字符；`[a-z]`范围内的任意一个字符；`A|B`A或者B

```sql
SELECT *FROM user WHERE name REGEXP '[张王]'
-- 查找邮件地址以zhangsan开头的玩家
SELECT *FROM player WHERE email REGEXP '^zhangsan'
-- 查找邮件地址以net结尾的玩家
SELECT *FROM player WHERE email REGEXP 'net$'
SELECT *FROM player WHERE email LIKE '%net'
```

```sql
SELECT * FROM user WHERE age > 18;
SELECT * FROM user WHERE age>18 AND username='lisi';
-- 模糊查询 %任意字符(可以是零) _单个字符
SELECT * FROM user WHERE username LIKE 'z%';
-- NULL判断（不能使用=NULL）
SELECT * FROM user WHERE age IS NULL;
SELECT * FROM user WHERE age IS  NOT NULL;
SELECT * FROM user WHERE age = ''
// NULL表示没有填，''空字符串表示填了，只是填的是空值
-- IN 集合查询
SELECT * FROM user WHERE age IN (18,20,22);
-- BETWEEN AND范围挑选
SELECT *FROM user WHERE age BETWEEN 1 AND 10;
```

#### 排序与分页

```sql
-- 排序 ASC升序(默认) DESC降序
SELECT * FROM user ORDER BY age DESC, id ASC;

-- 分页 LIMIT 公式：LIMIT (page-1)*size, size
SELECT * FROM user LIMIT 0,10;表示偏移量，表示从第一个开始，返回十个
SELECT * FROM user LIMIT 3;表示排序后的前三个
```

#### 聚合统计函数

`COUNT SUM AVG MAX MIN`

```sql
SELECT
COUNT(*) AS 总人数,
AVG(age) AS 平均年龄,
MAX(age) 最大年龄,
MIN(age) 最小年龄
SUBSTR (name，1，1) 表示从name字段的第一个字符开始截取一个字符，即截取首字符，即姓氏，中间数字表示从第几个开始，最后一个数字表示截取几个
FROM user;
```

#### 分组 GROUP BY \+ HAVING

- WHERE：分组前过滤；HAVING：分组后过滤

```sql
SELECT age,COUNT(*) num FROM user GROUP BY age HAVING num>1;
```

### DISTINCT去重+合并查询结果集UNION（并集）+合并结果集INTERSECT（交集）+EXCEPT(差集)

```sql
SELECT DISTINCT sex from player;
-- 类似于OR，不过OR用来合并查询条件，UNION用来合并查询结果，UNION会默认去除重复的记录，所以要保留两个都满足的要使用UNION ALL
SELECT *FROM user WHERE age BETWEEN 1 AND 10;
UNION
SELECT *FROM user WHERE exp BETWEEN 1 AND 3;
```

### 4\.3 更新 UPDATE

**生产环境必须加WHERE，否则全表更新**

```sql
UPDATE user SET password='888888',age=25 WHERE id=1;
```

### 4\.4 删除 DELETE

```sql
-- 条件删除
DELETE FROM user WHERE id=5;
-- 清空表，自增ID不重置
DELETE FROM user;
-- 快速清空表，重置自增，不可回滚
TRUNCATE TABLE user;
```

#### DELETE 与 TRUNCATE 区别

1. DELETE：DML语句，支持事务回滚，自增ID继续累加

2. TRUNCATE：DDL语句，不可回滚，重置自增主键，执行速度更快

## 5\. 多表联表查询

### 5\.1 内连接 INNER JOIN（取交集，只返回两个表中都有的数据）

```sql
SELECT u.username,o.order_name
FROM user u
INNER JOIN `order` o
ON u.id = o.uid;
```

### 5\.2 左连接 LEFT JOIN（左表全部，右表匹配，右表没有用NULL填充）

```sql
SELECT u.username,o.order_name
FROM user u
LEFT JOIN `order` o
ON u.id = o.uid;
```

### 5\.3 右连接 RIGHT JOIN

右表全部数据，匹配左表数据，左表没有用NULL填充

### 5\.4 子查询

```sql
SELECT * FROM user WHERE id IN (SELECT DISTINCT uid FROM `order`);
-- exists(子查询)判断子查询的结果是否存在,结果只返回0或1，0表示没有,1表示存在
SELECT exists(SELECT * FROM player WHERE level>100)
```

## 6\. 索引优化

### 6\.1 创建索引

```sql
-- 普通索引
CREATE INDEX idx_user_name ON user 表名(username)字段名;
-- 唯一索引
CREATE UNIQUE INDEX idx_unique_name ON user(username);
-- 全文索引
CREATE FULLTEXT INDEX idx_unique_name ON user(username);
-- 空间索引
CREATE SPATIAL INDEX idx_unique_name ON user(username);
-- 修改表结构时创建索引
alter table fast add index name_index (name)
```

### 6\.2 查看、删除索引

```sql
SHOW INDEX FROM user;
DROP INDEX idx_user_name ON user;
```

### 索引使用原则

1. 主键自动生成主键索引，效率最高

2. WHERE、JOIN、ORDER BY 后的字段建索引

3. 频繁更新修改的字段不建议建索引

4. 索引失效场景：`!=、IS NOT NULL、LIKE %xx、字段使用函数`

## 7\. 事务 InnoDB

### 7\.1 事务语法

```sql
START TRANSACTION;

UPDATE account SET money=money-100 WHERE id=1;
UPDATE account SET money=money+100 WHERE id=2;

COMMIT;  -- 提交生效
ROLLBACK; -- 回滚撤销
```

### 7\.2 四大特性 ACID

原子性、一致性、隔离性、持久性

### 7\.3 隔离级别

1. 读未提交

2. 读已提交（Oracle默认）

3. 可重复读（MySQL InnoDB默认）

4. 串行化

## 8\. 视图、常用函数、判断语法

### 8\.1 视图 VIEW

```sql
-- 创建视图
CREATE VIEW v_user_info 自定义视图名称
AS 
SELECT id,username,age FROM user WHERE age>=18;视图里数据筛选条件
-- 查看视图
SELECT * FROM v_user_info;
-- 删除视图
DROP VIEW IF EXISTS v_user_info;
-- 修改视图
ALTER VIEW v_user_info
AS
SELECT id,username,age FROM user WHERE age<=18
```

### 8\.2 内置常用函数

```sql
-- 字符串函数
SELECT CONCAT('张','三');
SELECT SUBSTRING('abcde',1,3);

-- 日期函数
SELECT NOW(),CURDATE(),CURTIME();
SELECT DATE_FORMAT(NOW(),'%Y-%m-%d %H:%i:%s');

-- 数学函数
SELECT ROUND(3.1415,2);
```

### 8\.3 IF / CASE 判断

```sql
-- IF单条件
SELECT username,IF(age>=18,'成年','未成年') AS status FROM user;

-- CASE多条件
SELECT
username,
CASE
WHEN age<18 THEN '少年'
WHEN age<30 THEN '青年'
ELSE '中年'
END AS age_group
FROM user;
```

## 9\. 用户与权限管理

```sql
-- 创建用户
CREATE USER 'test'@'localhost' IDENTIFIED BY '123456';

-- 授权
GRANT ALL ON test_db.* TO 'test'@'localhost';
FLUSH PRIVILEGES;

-- 回收权限+删除用户
REVOKE ALL ON test_db.* FROM 'test'@'localhost';
DROP USER 'test'@'localhost';
```

## 10\. MySQL高频易错点

1. 字符串、日期值必须使用单引号包裹

2. UPDATE、DELETE不加WHERE会操作全表，生产禁止裸写

3. NULL判断只能用 `IS NULL / IS NOT NULL`，不能用 `=NULL`

4. `LIKE '%关键词'` 索引失效，`LIKE '关键词%'` 可走索引

5. 主键删除后自增ID不会填补空缺

6. 关键字作为表名/字段名用反引号 ``order`` 包裹

7. DDL语句执行会自动提交事务，事务仅对DML增删改生效

## GORM

GORM 是 Go 语言主流 ORM（对象关系映射）框架，通过 Go 结构体映射 MySQL 数据表，自动生成 SQL、防 SQL 注入、简化数据库操作。 依赖驱动：`gorm.io/driver/mysql`

### 1.1 安装依赖

```bash
go get gorm.io/gorm
go get gorm.io/driver/mysql
```

### 1.2 MySQL 数据库连接模板

```go
package main

import (
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
	"log"
	"time"
)

// InitDB 初始化GORM连接MySQL
func InitDB() *gorm.DB {
	// DSN格式：用户名:密码@tcp(IP:端口)/数据库?参数
	// 生产完整DSN，增加超时参数
	dsn := "root:123456@tcp(127.0.0.1:3306)/test_db?charset=utf8mb4&parseTime=True&loc=Asia%2FShanghai&timeout=5s&readTimeout=30s&writeTimeout=30s"

	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info), // 开发：打印完整SQL日志
		// 生产环境配置日志：只打印错误SQL
		// Logger: logger.Default.LogMode(logger.Error),
	})
	if err != nil {
		log.Fatal("数据库连接失败:", err)
	}

	// 配置数据库连接池
	sqlDB, _ := db.DB()
	sqlDB.SetMaxOpenConns(20)                  // 最大并发连接数，超出请求阻塞等待
	sqlDB.SetMaxIdleConns(5)                   // 常驻空闲连接，减少连接创建开销
	sqlDB.SetConnMaxLifetime(1 * time.Hour)    // 连接最大存活时间，必须小于MySQL默认8小时断开时间
	sqlDB.SetConnMaxIdleTime(30 * time.Minute) // 空闲连接超时，释放闲置连接，防止连接泄露

	return db
}
```

#### DSN 格式详解

```
用户名:密码@tcp(地址:端口)/数据库名?charset=utf8mb4&parseTime=True&loc=Asia%2FShanghai
dsn := "root:密码@tcp(127.0.0.1:3306)/books?charset=utf8mb4&parseTime=True&loc=Asia%2FShanghai"
```

1. `/` 区分规则：`?` 前的分隔 `/` 是语法，无需编码；仅**参数内部特殊字符**需要 URL 编码
2. 核心参数说明

- `charset=utf8mb4`：支持 emoji 表情，禁止使用 utf8
- `parseTime=True`：自动解析 time.Time 时间类型，必填
- `loc=Asia%2FShanghai`：东八区，防止时间存为 UTC 时差 8 小时
- `timeout/readTimeout/writeTimeout`：连接、读写超时，生产环境必加

**常见需要编码的字符：**

| 字符 | 编码  | 示例                  |
| ---- | ----- | --------------------- |
| `/`  | `%2F` | `Asia%2FShanghai`     |
| `@`  | `%40` | 密码包含 @符号时编码  |
| `&`  | `%26` | 密码包含 & 符号时编码 |

### 2. 结构体映射数据表规则

### 2.1 基础映射规则

1. 结构体大驼峰 → 数据表小写下划线复数：`User` → `users`
2. 结构体字段大驼峰 → 字段小写下划线：`UserName` → `user_name`
3. `gorm:"primaryKey"` 标记主键，`autoIncrement` 自增
4. `column:xxx` 手动指定数据库列名
5. `size/not null/default/comment` 映射字段约束

### 2.2 内置 gorm.Model（软删除必备）

开发中 90% 表都会内嵌，自动携带主键、创建 / 更新时间、软删除标记

```go
// gorm.Model 等价以下四行
type Model struct {
	ID        uint           `gorm:"primaryKey;autoIncrement;comment:主键"`
	CreatedAt time.Time      `gorm:"autoCreateTime;comment:创建时间"`
	UpdatedAt time.Time      `gorm:"autoUpdateTime;comment:更新时间"`
	DeletedAt gorm.DeletedAt `gorm:"index;comment:软删除标记"`
}
```

### 2.3 四大字段作用

1. **ID**：默认主键，自增无符号整数
2. **CreatedAt**：创建记录时自动写入当前时间，不会自动修改
3. **UpdatedAt**：新增、每次更新记录都会刷新为当前时间
4. **DeletedAt**：实现软删除
   - 调用 `db.Delete(&user)` 不会真正 delete 数据
   - 只会给 DeletedAt 写入时间戳
   - 普通查询 `db.Find()` 自动忽略有删除时间的数据
   - 查已删除数据：`db.Unscoped().Find()`

### 2.4 完整模型定义示例

```go
import "time"

// 嵌套JSON结构体
type Gezi struct {
	Yuwen   int `json:"yuwen"`
	Math    int `json:"math"`
	English int `json:"english"`
	Physics int `json:"physics"`
}

type Student struct {
	gorm.Model
	Name  string `gorm:"not null;size:50;comment:学生姓名"`
	Age   int    `gorm:"default:18;comment:学生年龄"`
	// 序列化JSON存储，type:json 指定mysql字段类型为json而非longtext
	Score Gezi `gorm:"serializer:json;type:json;comment:学生分数" json:"score"`
	// 联合唯一索引
	CardNo string `gorm:"size:20;uniqueIndex:idx_name_card;comment:学号"`
	// 普通单列索引
	ClassId uint `gorm:"index;comment:班级id"`
	// 忽略字段，不映射数据库
	TempData string `gorm:"-"`
	// 仅创建可写入，更新不可修改
	CreateOnly string `gorm:"<-:create"`
}

type User struct {
	ID         uint      `gorm:"primaryKey;autoIncrement;comment:主键ID"`
	Username   string    `gorm:"size:50;not null;unique;comment:用户名"`
	Password   string    `gorm:"size:100;not null;comment:密码"`
	Age        int       `gorm:"default:18;comment:年龄"`
	Status     string    `gorm:"size:10;default:normal;comment:账号状态:normal/ban"`
	CreateTime time.Time `gorm:"autoCreateTime;comment:创建时间"`
	UpdateTime time.Time `gorm:"autoUpdateTime;comment:更新时间自动修改"`
}
```

**serializer:json 补充说明**

1. 自动序列化 / 反序列化，无需手动处理 json 字符串
2. 零值结构体存入数据库为`{}`，不会存 NULL
3. 增加`type:json`标签，数据库字段为 JSON 类型，支持 SQL 原生 JSON 查询

### 2.5 自动迁移建表

```go
db := InitDB()
// 根据结构体自动创建/更新数据表
err := db.AutoMigrate(&User{}, &Student{})
if err != nil {
	log.Fatal(err)
}
```

#### AutoMigrate 致命坑（生产必看）

1. **仅新增字段、新增索引；不会删除字段、不会修改字段长度 / 类型**
2. 仅本地开发使用，线上禁止直接执行，生产使用专业迁移工具 gorm-migrate

### 3. GORM 核心 CRUD 操作

### 3.1 新增 Create

```go
db := InitDB()

// 单条插入
u := User{
	Username: "zhangsan",
	Password: "123456",
	Age:      20,
}
db.Create(&u) // 插入成功后自动回填主键ID

// Omit：忽略字段，使用数据库默认值
u2 := User{Username: "lisi", Password: "666666"}
db.Omit("Age").Create(&u2) // age不赋值，使用default:18

// Select：仅插入指定字段
db.Select("Username", "Password").Create(&u2)

// 批量插入
users := []User{
	{Username: "lisi", Password: "666"},
	{Username: "wangwu", Password: "777"},
}
db.Create(&users)

// 大批量数据分批插入，避免数据包过大
db.CreateInBatches(users, 200) // 每200条执行一次insert
```

### 3.2 查询 Query

```go
var user User
var users []User

// 主键查询（仅默认ID主键可用简写）
db.First(&user, 1)
// SQL：SELECT * FROM `users` WHERE `users`.`id` = 1 ORDER BY `users`.`id` LIMIT 1;
db.Take(&user, 1)

// 条件Where查询
// 1. 字符串条件
db.Where("username = ?", "zhangsan").First(&user)
db.Where("age > ? AND username LIKE ?", 18, "%zhang%").Find(&users)
// 2. 结构体等值查询（自动忽略零值）
db.Where(&User{Username: "zhangsan", Age: 20}).Find(&users)

// OR / NOT 查询
db.Where("age > ?", 20).Or("username = ?", "lisi").Find(&users)
db.Not("username = ?", "zhangsan").Find(&users)

// IN查询
db.Where("age IN (?)", []int{18, 20, 22}).Find(&users)

// 分页
limit := 10
offset := (2 - 1) * limit
db.Limit(limit).Offset(offset).Find(&users)
// 封装分页通用作用域简化代码
db.Scopes(Pagination(2, 10)).Find(&users)

// 排序
db.Order("age desc, id asc").Find(&users)

// 指定字段查询
db.Select("id,username,age").Find(&users)
// 只查询单列，直接存入切片
var names []string
db.Model(&User{}).Select("username").Scan(&names)

// 统计总数
var count int64
db.Model(&User{}).Where("age > ?", 18).Count(&count)

// Exists 判断数据是否存在（性能优于Count）
var exists bool
db.Select("1").Where("username = ?", "zhangsan").Limit(1).Scan(&exists)
if exists {
	fmt.Println("用户已存在")
}
```

#### 查询方法对比表

| 方法  | 逻辑                                                     | 没找到数据报错？ |
| ----- | -------------------------------------------------------- | ---------------- |
| First | 按主键升序取第一条；条件匹配不到返回 `ErrRecordNotFound` | 报错             |
| Take  | 随机取一条；条件匹配不到返回 `ErrRecordNotFound`         | 报错             |
| Last  | 主键降序取第一条                                         | 报错             |
| Find  | 查询多条，无数据不报错，返回空切片                       | 不报错           |

#### 3.2.1 自定义主键场景

如果主键字段不叫 `ID`，必须手动标记 `primaryKey`，**不能使用数字简写查询**

```go
type User struct {
	UserId uint `gorm:"primaryKey;column:user_id"` // 自定义主键
	Name   string
}
// ❌ 错误简写
db.First(&user, 1)
// ✅ 正确写法，显式条件
db.First(&user, "user_id = ?", 1)
```

#### 3.2.2 复合主键

复合主键无法简写查询，必须拼接 Where 多条件

```go
type UserRole struct {
	UserId uint `gorm:"primaryKey"`
	RoleId uint `gorm:"primaryKey"`
}
// 查询 user_id=1, role_id=2
db.Where("user_id=? AND role_id=?", 1, 2).Take(&ur)
```

#### 3.2.3 记录不存在错误判断（业务必写）

First/Take/Last 查不到数据不会 panic，会返回固定错误，区分空数据和数据库异常

```go
import "errors"

err := db.Where("id=?", 999).First(&user).Error
if errors.Is(err, gorm.ErrRecordNotFound) {
	// 业务：数据不存在，返回前端404
} else if err != nil {
	// 数据库异常
}
```

#### 3.2.4 软删除查询规则

内嵌`gorm.Model`自动开启软删除，正常查询自动过滤已删除数据

```go
// 仅查询未删除数据（默认）
db.Find(&users)
// Unscoped：查询包含已软删除的数据
db.Unscoped().Where("id=?", 1).First(&user)
```

#### 3.2.5 通用分页作用域 Scope（复用分页逻辑）

```go
// 封装分页公共方法
func Pagination(page, size int) func(db *gorm.DB) *gorm.DB {
	return func(db *gorm.DB) *gorm.DB {
		return db.Limit(size).Offset((page - 1) * size)
	}
}
```

### 3.3 更新 Update

```go
var user User
db.First(&user, 1)

// 单个字段更新
db.Model(&user).Update("age", 25)

// map多字段更新：零值会更新到数据库
db.Model(&user).Updates(map[string]any{
	"age":      26,
	"password": "newpwd",
})

// 结构体更新：自动忽略零值，仅更新有值字段（推荐日常局部更新）
userUpdate := User{Username: "newName"}
db.Model(&user).Updates(userUpdate) // age=0不会覆盖库中原有age

// 强制更新结构体零值：搭配Select指定字段
db.Model(&user).Select("Username", "Age").Updates(User{Username: "test", Age: 0})

// 表达式自增/自减（库存、点赞、年龄，并发安全）
// age = age + 1
db.Model(&User{}).Where("id=?", 1).Update("age", gorm.Expr("age + ?", 1))
// 库存减5
db.Model(&Product{}).Update("stock", gorm.Expr("stock - ?", 5))

// 批量条件更新
db.Model(&User{}).Where("username = ?", "lisi").Update("age", 30)
```

#### db.Save 全量更新

```go
type User struct {
	ID   uint
	Name string
	Age  int
}

// 1. 新增（无主键值 → INSERT）
user := User{Name: "张三", Age: 18}
db.Save(&user)

// 2. 更新（存在主键 → UPDATE 全字段覆盖，零值会清空原有数据）
db.First(&user, 1)
user.Name = "李四"
user.Age = 0 // 零值会更新入库
db.Save(&user)

// Save 指定字段更新，忽略其他字段
db.Select("name", "age").Save(&user)
```

#### 更新方法对比表

| 方法                              | 更新范围     | 零值处理           | 适用场景               |
| --------------------------------- | ------------ | ------------------ | ---------------------- |
| `db.Save(&u)`                     | 全部字段     | 零值会覆盖库数据   | 完整表单提交，全量替换 |
| `db.Model(&u).Update("name","a")` | 单个字段     | 零值会更新         | 仅修改单个字段         |
| `db.Model(&u).Updates(map)`       | 多个指定字段 | map 内零值会更新   | 需要主动清空某些字段   |
| `db.Model(&u).Updates(struct)`    | 多个指定字段 | 结构体零值自动忽略 | 日常局部更新，推荐     |

#### 安全机制：禁止无条件全表更新

```go
// ❌ GORM直接拦截，报错防止误操作清空全表
db.Model(&User{}).Update("age", 18)
// ✅ 必须添加条件
db.Model(&User{}).Where("1=1").Update("age", 18)
```

### 3.4 删除 Delete

```go
// 软删除（内嵌gorm.Model，仅填充deleted_at时间，不物理删除）
db.Delete(&User{}, 1)

// Unscoped 物理彻底删除
db.Unscoped().Delete(&User{}, 1)

// 条件批量软删除
db.Where("age < ?", 18).Delete(&User{})

// 恢复软删除数据：将deleted_at置空
db.Unscoped().Model(&User{}).Where("id=?", 1).Update("deleted_at", nil)
```

### 4. GORM 进阶常用功能

### 4.1 事务

#### 方式 1：手动事务（Begin/Rollback/Commit）

```go
tx := db.Begin()

// 执行数据库操作
if err := tx.Create(&u1).Error; err != nil {
	tx.Rollback() // 出错回滚
	return
}
tx.Create(&u2)

tx.Commit() // 正常提交
```

#### 方式 2：自动事务（企业推荐，代码简洁）

内部自动处理回滚与提交，操作必须使用 tx 对象，不能用原始 db

```go
err := db.Transaction(func(tx *gorm.DB) error {
	if err := tx.Create(&u1).Error; err != nil {
		return err // 返回错误自动回滚
	}
	tx.Create(&u2)
	return nil // 无错误自动提交
})
if err != nil {
	fmt.Println("事务执行失败")
}
```

### 4.2 原生 SQL 执行

```go
var list []User
db.Raw("SELECT * FROM users WHERE age > ?", 18).Scan(&list)

// 执行更新/删除原生SQL
db.Exec("UPDATE users SET age = ? WHERE id = ?", 22, 1)
```

### 4.3 预加载关联查询 Preload（解决 N+1 查询）

适用于一对多、一对一表关联，一次性查询主表 + 关联表数据

```go
// 一对多示例：用户 拥有多个订单
type User struct {
	gorm.Model
	Name   string
	Orders []Order // 一对多关联
}
type Order struct {
	gorm.Model
	UserId uint  // 外键关联用户ID
	Price  float64
}

// 预加载用户对应的全部订单
var user User
db.Preload("Orders").First(&user, 1)
```

### 4.4 模型生命周期钩子（BeforeCreate/AfterUpdate）

新增、更新、删除前后自动执行自定义逻辑，常用于密码加密、数据赋值

```go
// 用户创建前自动加密密码
func (u *User) BeforeCreate(tx *gorm.DB) error {
	u.Password = Md5Encrypt(u.Password)
	return nil
}
```

### 5. 生产环境避坑与最佳实践（面试高频）

1. SQL 防注入：禁止手动拼接 SQL 字符串，统一使用`?`占位符传参；
2. 更新区分：局部修改优先`Updates(结构体)`，避免 Save 全量覆盖零值；
3. 迁移规范：线上禁用 AutoMigrate，使用专业迁移脚本工具；
4. 连接池配置：必须设置连接超时参数，防止连接泄露、MySQL 断开报错；
5. 软删除规范：所有业务表内嵌`gorm.Model`，统一使用 Delete 软删除；
6. 空数据判断：First/Take 查询必须捕获`gorm.ErrRecordNotFound`区分业务空数据与数据库异常；
7. 批量数据：上万条插入使用 CreateInBatches 分批写入，避免超大 SQL 包；
8. 并发更新：库存、点赞自增使用`gorm.Expr`表达式，禁止先查后改（并发超卖）；
9. 时间规范：DSN 统一配置 Asia/Shanghai 时区，避免时差问题；
10. 字符集：全部使用 utf8mb4，兼容 emoji 表情。

### 6. 拓展：Gin + GORM 整合简单示例（贴合你的图书管理项目）

### 全局初始化 DB

```go
// global/global.go
package global
import "gorm.io/gorm"
var DB *gorm.DB
```

### main 全局注入

```go
func main() {
	global.DB = InitDB()
	r := gin.Default()
	r.POST("/book/create", controller.CreateBook)
	r.Run(":8080")
}
```

### 控制器 CRUD（搭配你之前统一响应封装 Fail/Success）

```go
func CreateBook(c *gin.Context) {
	var req Book
	err := c.ShouldBindJSON(&req)
	if err != nil {
		Fail(c, 400, "参数校验失败"+err.Error())
		return
	}
	req.ID = uuid.NewString()
	err = global.DB.Create(&req).Error
	if err != nil {
		Fail(c, 500, "创建图书失败")
		return
	}
	Success(c, req)
}
```

## JWT

# Gin\-JWT 学习文档

# Gin‑JWT 学习文档

> 依赖：

```Bash
go get github.com/gin-gonic/gin
go get github.com/golang-jwt/jwt/v5
```

## 目录

1. JWT 基础概念

2. JWT 三部分结构

3. 常用 Claims 载荷字段

4. Go 生成 JWT 代码基础语法

5. Go 解析 JWT 基础语法

6. ✅重点：Gin JWT 拦截器（中间件）原理 \+ 完整代码

7. JWT 存在的问题

8. Redis 如何解决 JWT 注销问题

9. 常见坑点

10. 安全加固对比（旧隐患代码 vs 生产加固代码）

11. 工业级双Token机制 AccessToken \+ RefreshToken

12. 密钥安全规范

13. Payload载荷存储最佳实践

14. 前端存储JWT安全建议

15. 面试速记问答

---

## 1\.JWT 基础概念

**JWT\(JSON Web Token\)**：是一种**无状态**的身份认证凭证。

> 无状态：服务端不需要在服务器内存 / 数据库保存会话信息，所有用户信息加密放在 token 字符串里交给客户端存储。

流程：

1. 用户登录，账号密码校验通过 → 服务端生成 JWT 字符串返回给前端

2. 前端把 token 存到 localStorage/cookie

3. 后续每次请求，HTTP Header 带上 `Authorization: token字符串`

4. 服务端中间件拦截请求，校验 token 签名、是否过期；校验通过才放行接口

> 和 session 对比

- Session：服务端存会话，客户端只存 sessionId；可以主动销毁会话；需要存储。

- JWT：会话数据全部放在 token，服务端不存；**本身不能主动失效**。

## `jwt.NewWithClaims(signingMethod, claims) *jwt.Token`

**作用：创建一个未签名的 Token 对象，只是内存对象，还不是最终给前端的 token 字符串。**

### 参数

1. 第 1 参数：签名算法

- `jwt.SigningMethodHS256`：HS256 对称加密（最常用）

- 还有 HS384、HS512；RSA 非对称 `jwt.SigningMethodRS256`

1. 第 2 参数：Claims 载荷，可以是 `jwt.MapClaims` 或者自定义结构体（实现`jwt.Claims`）

- `jwt.MapClaims` 本质：`map[string]any`

### 返回值

- 返回 `*jwt.Token` 指针对象（内存对象，**不是字符串**）

- `err` 不在这个函数返回！**这个函数不会出错，错误出现在后面 ****`SignedString()`**

```Go
claims := jwt.MapClaims{
    "username":"admin",
    "exp": time.Now().Add(2*time.Hour).Unix(),
}
// 入参：算法 + 载荷
token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
// token 类型：*jwt.Token
```

> 注意：此时 token 只是内存结构体，不能返回前端，**必须调用 SignedString 签名**。

## time 包在 JWT 载荷中常用语法

> JWT 标准字段 `exp` / `iat` / `nbf` 存储：**Unix 时间戳，单位：秒**

> **`exp`**** 必须是**秒\*\* `.Unix()`，不要 `.UnixMilli()`。

### 1）time\.Now\(\)

```Go
now := time.Now()
// 返回 time.Time 类型：本地系统当前时间，时间对象，不是数字
```

### 2）\.Unix \(\) ✅JWT 最常用

```Go
sec := time.Now().Unix()
// 返回 int64，Unix时间戳【秒】
// ✅用于给 exp、iat、nbf赋值
```

❌禁止：`time.Now().UnixMilli()` 返回**毫秒**，放进 exp 会导致 token 立刻过期！

### 3）时间加减：Add \(\) 设置过期时间

```Go
// 当前时间 + 2小时
twoHourLater := time.Now().Add(2 * time.Hour)
exp := twoHourLater.Unix() // 转为秒时间戳
claims := jwt.MapClaims{
        "username": "admin",
        "exp":      exp, // 填入秒时间戳
}
```

支持的 Duration 常量：

- `time.Hour` 小时

- `time.Minute` 分钟

- `time.Second` 秒
  示例：

```Go
exp: time.Now().Add(time.Hour * 2).Unix(),   // 2小时过期
exp: time.Now().Add(time.Minute * 30).Unix(),// 30分钟过期
exp: time.Now().Add(time.Second * 120).Unix(),//120秒过期
```

### 4）jwt/v5 内置 RegisteredClaims（自定义结构体用）

**使用****`jwt.RegisteredClaims`****自定义结构体，用****`jwt.NewNumericDate(timeObj)`****，不要手动传时间戳数字。**

```Go
type UserClaims struct {
        Username string `json:"username"`
        UserID   int    `json:"user_id"`
        jwt.RegisteredClaims
}
// 签发时
claims := UserClaims{
        Username: "admin",
        UserID:   1001,
        RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(2 * time.Hour)), // 过期时间
                IssuedAt:  jwt.NewNumericDate(time.Now()),                    // 签发时间 iat
        },
}
```

- `jwt.NewNumericDate(t time.Time)`：把`time.Time`转为 jwt 需要的时间对象

> 使用 RegisteredClaims 时，**不需要手动写\.Unix \(\)**，库内部自动处理秒时间戳。

### 5）时间戳秒转回 time\.Time

当你拿到一个 exp 时间戳（int64 秒），想还原时间对象：

```Go
expTs := int64(1756000000)
t := time.Unix(expTs, 0)
// 参数1：秒；参数2：纳秒
fmt.Println(t)
```

## `token.SignedString(secret) (tokenString string, err error)`

**作用：使用密钥对 token 做签名，生成最终的 ****`.`**** 分割的 JWT 字符串，返回给前端。**

### 参数

- `secret`：**\[\]byte 字节切片**，密钥。 ❌错误：传字符串 `"abc123"` ✅正确：`[]byte("abc123")`

### 返回值

1. `tokenString string`：最终 JWT 字符串 `xxxx.yyyyy.zzzzz`，交给前端存起来

2. `err error`：错误：密钥为空、算法不支持等

```Go
secret := []byte("my-secret-123456")
tokenStr, err := token.SignedString(secret)
if err != nil {
    // 签名失败
}
// tokenStr：字符串，返回前端
```

> ✨总结： `NewWithClaims`：造 token 对象；`SignedString`：签名产出字符串。

## 3\. `jwt.Parse(tokenString string, keyFunc func(*jwt.Token) (interface{}, error)) (*jwt.Token, error)`

**作用：解析前端传过来的 token 字符串，校验签名、校验 exp 过期时间。**

### 参数

1. 第 1 参数：`tokenString string`，前端 http 传过来的 token 原始字符串。

2. 第 2 参数：**密钥回调函数 keyFunc**

```Go
func(token *jwt.Token) (interface{}, error) {
    return secret, nil
}
```

- 入参：解析出来的`*jwt.Token`对象（还没校验签名）

- 返回值 1：密钥（必须`[]byte`）；返回值 2：error

> 框架内部逻辑：调用你这个函数拿到密钥，去校验签名是否合法。

### 返回值

1. `*jwt.Token`：解析后的 token 内存对象

2. `err error`：解析失败原因 常见 err 场景：

- token 格式错误，少`.`

- 签名不匹配（密钥错误、token 被篡改）

- token 已经过期 \(exp 时间到\)

- 算法不匹配

> ⚠️重要：**err \!= nil 就代表校验失败，直接 401 拦截**。

❌旧版本（存在安全隐患：未校验alg算法，存在算法混淆攻击，仅学习对比，不要上生产）

```Go
tokenParse, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
        return []byte("my‑secret‑123456"), nil
})
```

✅加固版本（生产推荐：校验签名算法白名单，拒绝none/其他非法算法）

```Go
tokenParse, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
        // 校验必须是HMAC‑HS256算法
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("非法签名算法：%v", token.Header["alg"])
        }
        return []byte("my‑secret‑123456"), nil
})
```

> 💡知识点：Header里面的`alg`是客户端可控，攻击者可以篡改alg为`none`绕过签名校验；必须服务端做算法白名单校验。

### 拓展：`jwt.ParseWithClaims` 生产用法

> 当使用**自定义结构体UserClaims**，可以直接使用`ParseWithClaims`，省去手动做类型断言。

```Go
// UserClaims 自定义载荷结构体
type UserClaims struct {
        Username string `json:"username"`
        UserID   int    `json:"user_id"`
        jwt.RegisteredClaims
}

// ❌旧方式：jwt.Parse + 手动类型断言
tokenParse, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("非法签名算法：%v", token.Header["alg"])
        }
        return secret, nil
})
if err != nil || !tokenParse.Valid {
        return err
}
uc, ok := tokenParse.Claims.(*UserClaims) // 需要手动断言
if !ok {
        return fmt.Errorf("claims解析失败")
}

// ✅推荐方式：ParseWithClaims，自动填充结构体，不需要手动断言
uc := &UserClaims{}
tokenParse, err := jwt.ParseWithClaims(tokenStr, uc, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("非法签名算法：%v", token.Header["alg"])
        }
        return secret, nil
})
if err != nil || !tokenParse.Valid {
        return err
}
// 直接使用uc.Username、uc.UserID，无需再次断言
fmt.Println(uc.UserID, uc.Username)
```

- `tokenParse`：**`*jwt.Token`****指针对象（内存结构体），不是密钥，不是字符串！**

> 和登录时 `token := jwt.NewWithClaims(...)` 返回的是同一种类型结构体。
> `*jwt.Token`结构体内部主要字段：

1. `Header map[string]any`：JWT 头部，算法信息

2. `Claims jwt.Claims`：**载荷接口，存放用户数据（username/userID/exp）**，这就是我们要拿的数据。

3. `Signature []byte`：解析出来的签名部分

4. `Valid bool`：bool 标记，签名、过期校验是否通过。

> 总结：

- `tokenStr`：前端传过来的**字符串**

- `tokenParse`：解析之后，Go 内存里的\*\*`*jwt.Token`结构体对象\*\*。

- secret：后端本地密钥，**不会出现在 tokenParse 里面**，只用于校验。

> 回调函数里面的形参 `func(token *jwt.Token)`，这个入参 token 也是解析出来还没校验的`*jwt.Token`对象，可以读取 Header 拿到算法，一般 demo 直接返回 secret 即可。

---

## 4\. `token.Valid` 布尔值

类型：`bool`

- `true`：签名校验通过，并且 exp 没有过期

- `false`：校验不通过

> 注意：只要 `jwt.Parse` 返回 err 非 nil，`token.Valid` 一定是 false。 标准写法：`if err != nil || !token.Valid { 拦截 }`

❌旧版本：全部错误统一返回“token无效”，无法区分过期、篡改、格式错误

```Go
if err != nil || !tokenParse.Valid {
        c.AbortWithStatusJSON(401, gin.H{"code":401,"msg":"token无效或者已过期: " + err.Error()})
        return
}
```

✅加固版本：使用jwt库的错误常量区分不同错误，给前端精准提示

```Go
import "errors"

if err != nil || !tokenParse.Valid {
        var msg string
        switch {
        case errors.Is(err, jwt.ErrTokenExpired):
                msg = "token已过期，请刷新令牌"
        case errors.Is(err, jwt.ErrTokenSignatureInvalid):
                msg = "token签名非法，可能被篡改"
        default:
                msg = "token校验失败"
        }
        c.AbortWithStatusJSON(401, gin.H{"code": 401, "msg": msg})
        return
}
```

```Go
if err != nil || !tokenParse.Valid {
    c.AbortWithStatusJSON(401, gin.H{"msg":"token无效"})
    return
}
```

> 坑：不要只判断 `err == nil`，理论上要同时判断 token\.Valid；v5 版本大部分情况 err 不为空的时候 Valid=false，但规范要求两者一起判断。

---

## 5\. `claims, ok := token.Claims.(jwt.MapClaims)` 类型断言

**`token.Claims`****是接口，不能直接****`claims["key"]`****，必须先断言。**
**类型断言务必接收第二个返回值****`ok`****，防止 panic。**

### `token.Claims`

属性：`token.Claims`，类型是接口 `jwt.Claims`，存放载荷数据。

> Go 接口不能直接拿 key 取值，必须**类型断言**转成实际类型。
> 语法：

```Go
claims, ok := token.Claims.(jwt.MapClaims)
```

### 参数 / 解释

- `token.Claims`：接口变量

- `jwt.MapClaims`：目标类型（`map[string]any`）

### 返回两个值

1. `claims`：断言成功 → `jwt.MapClaims`（map，可以 `claims["username"]`取值）；断言失败为 nil

2. `ok bool`

   - `ok=true`：断言成功，可以使用 claims

   - `ok=false`：类型不匹配，claims 不可用

```Go
claims, ok := token.Claims.(jwt.MapClaims)
if !ok {
    // 载荷解析异常，拦截401
    return
}
username := claims["username"].(string)
userID := claims["userID"].(float64) // jwt数字解析出来是float64！！坑点
```

> ⚠️大坑： JWT json 解析数字全部为`float64`，即使你存 int。

```Go
// 错误
userID := claims["userID"].(int) // panic
// 正确
userID := int(claims["userID"].(float64))
```

> 如果是自定义结构体 Claims：

```Go
uc, ok := token.Claims.(*UserClaims)
```

## 类型断言（重点，JWT 必踩坑）

### 基础语法

```Go
值, ok := 接口变量.(目标类型)
```

- 如果 `ok == true`：断言成功，`值` 就是目标类型

- 如果 `ok == false`：断言失败，`值` 为该类型零值，**不会 panic**

> ⚠️ 不要省略 `ok`，直接 `token.Claims.(jwt.MapClaims)`，失败会直接 panic 崩溃服务。

### 场景 1：把 jwt\.Claims 接口断言成 MapClaims

```Go
// token.Claims 是 jwt.Claims 接口类型，不能直接["key"]取值
claims, ok := token.Claims.(jwt.MapClaims)
if !ok {
    // 类型不对，鉴权失败，401
    return
}
// claims 现在本质 map[string]any，可以读取字段
```

### 场景 2：从 MapClaims 读取各个字段的断言

`jwt.MapClaims` = `map[string]any`，JSON 反序列化规则：

- JSON 字符串 → Go `string`

- JSON 数字 → Go **`float64`****（非常重要！不会是 int）MapClaims 中数字解析出来一定是****`float64`****，不能直接断言 int。**

- JSON 布尔 → `bool`
  示例载荷数据：

```Go
claims := jwt.MapClaims{
        "username": "admin",
        "userID":   1001,
        "isAdmin":  true,
        "exp":      time.Now().Add(2 * time.Hour).Unix(),
}
```

读取写法：

```Go
// ✅字符串
username, ok := claims["username"].(string)
if !ok { /*类型错误*/ }
// ✅数字！！jwt解析出来数字是float64，不能直接断言int！
userIDFloat, ok := claims["userID"].(float64)
if !ok { /*类型错误*/ }
userID := int(userIDFloat) // 转int使用
// ✅布尔
isAdmin, ok := claims["isAdmin"].(bool)
```

> ❌错误示范（会 panic）

```Go
userID := claims["userID"].(int) // 报错！json数字解析为float64
```

### 场景 3：自定义 Claims 结构体的类型断言

```Go
type UserClaims struct {
        Username string `json:"username"`
        UserID   int    `json:"user_id"`
        jwt.RegisteredClaims // 内置 exp,iat,nbf,jti 标准字段
}
// 解析token之后断言为自定义结构体指针
uc, ok := token.Claims.(*UserClaims)
if !ok {
        // 失败401
        return
}
// 直接点取值，不需要再二次断言，类型安全
fmt.Println(uc.Username, uc.UserID)
fmt.Println(uc.ExpiresAt) // 标准时间字段
```

### 类型断言总结表

| 原始值        | 断言目标类型                          |
| ------------- | ------------------------------------- |
| 字符串        | `(string)`                            |
| 数字          | `(float64)`，之后手动转 int           |
| bool          | `(bool)`                              |
| token\.Claims | `.(jwt.MapClaims)` / `.(*UserClaims)` |

## 6\.`tokenStr := c.GetHeader("Authorization")` Gin 获取请求头

Gin 上下文方法：`c.GetHeader(key string) string`

### 参数

- `"Authorization"`：http 请求头 key 名称，大小写不敏感。

### 返回值

- `string`：请求头对应 value。

- 如果前端没传这个 header，返回**空字符串 ****`""`**。

```Go
tokenStr := c.GetHeader("Authorization")
if tokenStr == "" {
    // 没有携带token，直接401
    c.AbortWithStatusJSON(401, gin.H{"msg":"缺少token"})
    return
}
```

> 两种 header 约定：

1. 简单模式：`Authorization: eyJhbGci...` → 直接拿值使用

2. Bearer 模式（标准）：`Authorization: Bearer eyJhbGci...` 需要裁剪前缀 7 个字符 `"Bearer "`：

```Go
import "strings"
tokenStr := c.GetHeader("Authorization")
tokenStr = strings.TrimPrefix(tokenStr, "Bearer ")
if tokenStr == "" {
    // ...
}
```

# 高频坑点汇总

1. `SignedString(secret)` secret 必须`[]byte`，不能直接传字符串。

2. `exp` 是**秒**，`time.Now().Unix()`，不要 UnixMilli 毫秒。

3. MapClaims 里面数字读取出来是`float64`，不能直接断言 int。

4. `jwt.Parse`第二个参数是回调函数，**不是直接传 secret**。

5. `token.Claims`是接口，不能直接`token.Claims["username"]`，必须类型断言。

6. `c.GetHeader()`没有该 header 返回空字符串，不是 nil。

7. `NewWithClaims`得到的是对象，不是字符串，必须 SignedString。

# 完整流程串联（生成 \+ 解析）

```Go
// ==========【签发】============
secret := []byte("secret123")
claims := jwt.MapClaims{
    "username":"admin",
    "userID": 1001,
    "exp": time.Now().Add(time.Hour*2).Unix(),
}
// 1. 创建token对象
token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
// 2. 签名得到字符串返回前端
tokenStr, err := token.SignedString(secret)
// ==========【中间件解析】============
// 3. Gin从header拿token字符串
tokenStr := c.GetHeader("Authorization")
// 4. 解析token字符串
tokenParse, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
    return secret, nil
})
if err != nil || !tokenParse.Valid {
    c.AbortWithStatusJSON(401, gin.H{"msg":"鉴权失败"})
    return
}
//5. 类型断言取出载荷
claims, ok := tokenParse.Claims.(jwt.MapClaims)
if !ok {
    c.AbortWithStatusJSON(401, gin.H{"msg":"claims解析失败"})
    return
}
username := claims["username"].(string)
```

完整正确流程梳理：

1. **签发（登录）**

   - `jwt.NewWithClaims(算法, claims)`：内存创建**未签名的 \*jwt\.Token 对象**，只有 header、payload。

   - `token.SignedString(secret)`：后端本地密钥 secret 对 header\+payload 做 HS256 签名，把签名拼到末尾，生成`xxx.yyy.zzz`字符串返回前端。

2. token 字符串三部分全部公开；secret 保存在后端，**绝不下发前端**。

3. 鉴权（中间件）

   - 前端请求头`Authorization`带上完整 token 字符串。

   - `jwt.Parse(tokenStr, keyFunc)`
     ：传入前端来的 token 字符串 \+ 回调函数返回后端本地 secret。

       - 库内部拆分 token 三部分，使用你返回的 secret 重新计算签名，**对比 token 自带的签名**，同时校验`exp`过期时间。

   - 如果签名不一致 / 过期 / 格式错误：`err != nil`。

   - 校验全部通过：从 token 中提取出载荷`claims`。

   - 类型断言拿到业务字段（userID、username），存入 Gin 上下文，给业务接口使用。

## 类型断言拿到 claims 之后，后端业务一般怎么使用载荷？

两种主流用法：**①存 Gin 上下文（最常用） ②直接在中间件内使用**

> 场景：claims 里面存放 `userID`、`username`，代表当前登录用户。 注意：`jwt.MapClaims`读取数字是`float64`要转 int。

### 方式 1：c\.Set \(\) 存入 Gin 上下文，业务接口通过 c\.Get \(\) 获取【企业项目标准写法】

中间件内部：

```Go
// 解析成功，类型断言
claims, ok := tokenParse.Claims.(jwt.MapClaims)
if !ok {
    c.AbortWithStatusJSON(401, gin.H{"msg":"claims解析失败"})
    return
}

// 提取业务字段
username := claims["username"].(string)
userID := int(claims["userID"].(float64)) // jwt数字是float64

// ✅核心：存入gin.Context上下文，键值对，后续业务接口取用
c.Set("username", username)
c.Set("userID", userID)

c.Next() // 放行到业务handler
```

**在受保护的业务接口中拿取登录用户信息：**

❌旧写法（隐患：忽略ok返回值，接口panic风险，学习用）

```Go
authGroup.GET("/student/list", func(c *gin.Context) {
        username, _ := c.Get("username")
        userID, _ := c.Get("userID") // 直接丢弃ok，类型不对会panic
        c.JSON(200, gin.H{
                "username": username,
                "userID":   userID,
        })
})
```

✅安全写法：必须接收`ok`做二次类型断言

```Go
authGroup.GET("/student/list", func(c *gin.Context) {
        usernameRaw, ok := c.Get("username")
        if !ok {
                c.AbortWithStatusJSON(401, gin.H{"msg":"用户信息不存在"})
                return
        }
        username, ok := usernameRaw.(string)
        if !ok {
                c.AbortWithStatusJSON(401, gin.H{"msg":"用户信息类型异常"})
                return
        }

        userIDRaw, ok := c.Get("userID")
        if !ok {
                c.AbortWithStatusJSON(401, gin.H{"msg":"用户信息不存在"})
                return
        }
        userID, ok := userIDRaw.(int)
        if !ok {
                c.AbortWithStatusJSON(401, gin.H{"msg":"用户信息类型异常"})
                return
        }

        c.JSON(200, gin.H{
                "username": username,
                "userID":   userID,
        })
})
```

> 💡生产更优实践：**直接把****`*UserClaims`****结构体存入上下文，业务只断言一次结构体指针，减少重复断言**

```Go
// 中间件内
c.Set("claims", uc)

// 业务handler
claimsRaw, ok := c.Get("claims")
if !ok {
        c.AbortWithStatusJSON(401, gin.H{"msg":"未登录"})
        return
}
claims, ok := claimsRaw.(*UserClaims)
if !ok {
        c.AbortWithStatusJSON(401, gin.H{"msg":"类型错误"})
        return
}
fmt.Println(claims.UserID, claims.Username)
```

### 方式 2：自定义 Claims 结构体（生产环境推荐，避免大量类型断言）

```Go
// 定义载荷结构体
type UserClaims struct {
        Username string `json:"username"`
        UserID   int    `json:"user_id"`
        jwt.RegisteredClaims
}

// 解析token后断言
uc, ok := tokenParse.Claims.(*UserClaims)
if !ok {
        c.AbortWithStatusJSON(401, gin.H{"msg":"claims解析失败"})
        return
}

// 直接点调用，不用断言！
fmt.Println(uc.Username)
fmt.Println(uc.UserID)

// 存入上下文
c.Set("userClaims", uc)
c.Next()
```

业务接口获取：

```Go
authGroup.GET("/info", func(c *gin.Context) {
        uc, _ := c.Get("userClaims")
        claims := uc.(*UserClaims)
        fmt.Println(claims.UserID)
})
```

### claims 载荷常见业务用途

1. **记录操作人**：新增 / 修改数据库记录时，把`userID`作为创建人 ID 存入数据库。

2. **数据权限控制**：根据`userID`，只查询属于该用户的数据，不能看别人的数据。

3. **日志打印**：打印接口日志，记录当前是谁在调用接口。

4. **简单权限判断**：claims 里面带上角色`role`，业务判断是否是管理员。

> ⚠️重要提醒： claims 里面的数据来自前端传来的 token，**虽然签名校验防篡改，但不要无条件信任业务数据**。 JWT 保证：载荷没有被篡改；但不能替代数据库权限校验。例如：就算 token 里 userID=1001，也不能直接允许修改 id=2001 的用户数据，依然要做业务权限判断。

## 2\.JWT 三部分结构

`header.payload.signature` 三部分用`.`分割，base64 编码，不是加密！可以解码看内容。

1. **Header 头部**：算法类型，例如 HS256

2. **Payload 载荷 \(Claims\)**：存放业务数据（用户 id、用户名、过期时间），不要放密码等敏感信息！base64 可解码。

3. **Signature 签名**：`header+payload + 密钥secret` 加密生成，用来校验 token 有没有被篡改。

> ⚠️ payload 只是编码，不是加密！不要存放密码。secret 才是密钥，**不能泄露**。

## 3\.Claims 载荷字段

分为注册声明（标准字段）和自定义字段

| 字段                                     | 含义                                          |
| ---------------------------------------- | --------------------------------------------- |
| `iss`                                    | 签发者                                        |
| `sub`                                    | 主题                                          |
| `iat`                                    | issued at，签发时间戳                         |
| `exp`                                    | expire，**过期时间戳（Unix 时间秒）**，最常用 |
| `nbf`                                    | 在此之前不可用                                |
| `jti`                                    | token 唯一 id                                 |
| 自定义：`username`、`userID`等业务字段。 |                                               |
| Go‑jwt/v5 中两种 Claims：                |                                               |

1. `jwt.MapClaims` map \[string\] any，简单，适合快速写 demo

2. 自定义结构体实现 `jwt.Claims` 接口，项目正式开发用。

## 4\.Go 生成 JWT 基础语法

```Go
package main
import (
        "fmt"
        "time"
        "github.com/golang-jwt/jwt/v5"
)
func main() {
        secret := []byte("my-secret-999") // 密钥，项目放到配置文件，不要硬编码
        // 载荷
        claims := jwt.MapClaims{
                "username": "admin",
                "userID":   1001,
                "exp":      time.Now().Add(time.Hour * 2).Unix(), // 2小时后过期
        }
        // 使用HS256算法创建token对象
        token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
        // 使用密钥签名，生成最终token字符串
        tokenStr, err := token.SignedString(secret)
        if err != nil {
                panic(err)
        }
        fmt.Println(tokenStr)
}
```

## 5\.Go 解析 JWT 基础语法

```Go
secret := []byte("my-secret-999")
// tokenStr 前端传过来的token字符串
token, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
        // 返回签名密钥
        return secret, nil
})
if err != nil {
        // 解析失败：签名错误、格式错误、过期
        fmt.Println("解析失败:", err.Error())
        return
}
// token.Valid 为true代表校验通过
if token.Valid {
        claims, ok := token.Claims.(jwt.MapClaims)
        if ok {
                fmt.Println(claims["username"])
                fmt.Println(claims["userID"])
        }
}
```

> `jwt.Parse`内部自动帮我们做：

1. 校验签名是否被篡改

2. 校验 exp 过期时间是否已经到期

---

# ✅重点：Gin JWT 拦截器（中间件）

> Gin 中间件本质：`gin.HandlerFunc`，可以拦截请求，**c\.AbortWithStatusJSON 终止请求**；c\.Next \(\) 放行执行后续业务 handler。

### JWT 拦截器完整执行逻辑

1. 从请求头 `Authorization` 获取 token 字符串

2. 判断 token 是否为空 → 为空直接 401，Abort 终止请求

3. 调用`jwt.Parse()`解析 token，传入密钥校验签名、过期时间

4. 如果解析出错 /token 无效 → 返回 401 未授权，Abort 拦截

5. **校验成功：把解析出来的用户信息存入 gin 上下文 c\.Set \(\)，给后续业务接口使用**

6. `c.Next()`放行，执行后面的接口逻辑

> 常见错误写法：只解析 token，**没有把用户信息放到 c 上下文**，业务拿不到登录用户；忘记 Abort，拦截失败接口依然执行。

### 完整 JWT 中间件代码示例

```Go
// JWTMiddleware JWT鉴权拦截器
func JWTMiddleware(jwtSecret []byte) gin.HandlerFunc {
        return func(c *gin.Context) {
                // 1.获取header中的token
                tokenStr := c.GetHeader("Authorization")
                if tokenStr == "" {
                        c.AbortWithStatusJSON(401, gin.H{
                                "code": 401,
                                "msg":  "Authorization 请求头缺少token",
                        })
                        return
                }
                // 2.解析校验token
                token, err := jwt.Parse(tokenStr, func(token *jwt.Token) (interface{}, error) {
                        return jwtSecret, nil
                })
                // 解析失败场景：签名错误、过期、格式不对
                if err != nil || !token.Valid {
                        c.AbortWithStatusJSON(401, gin.H{
                                "code": 401,
                                "msg":  "token无效或者已过期: " + err.Error(),
                        })
                        return
                }
                // 3.提取载荷claims
                claims, ok := token.Claims.(jwt.MapClaims)
                if !ok {
                        c.AbortWithStatusJSON(401, gin.H{"msg": "claims解析失败"})
                        return
                }
                // 4.✅关键：存入gin上下文，后续接口可以 c.Get("username") 获取登录用户
                c.Set("username", claims["username"])
                c.Set("userID", claims["userID"])
                // 5.放行，执行后续业务handler
                c.Next()
        }
}
```

### 如何在 Gin 中使用拦截器

两种用法：

1. **全局中间件**：所有路由全部拦截（几乎不用，因为登录接口不需要 token）

2. **路由组中间件（最常用）**：给一组需要鉴权的接口统一加拦截器，登录接口放在组外面。

```Go
func main() {
        r := gin.Default()
        secret := []byte("my-secret-999")
        // 公开接口，不需要jwt拦截，登录接口
        r.POST("/login", loginHandler)
        // 创建鉴权路由组，组内所有接口都会先走JWTMiddleware拦截器
        authGroup := r.Group("/api")
        authGroup.Use(JWTMiddleware(secret)) //挂载JWT拦截器
        {
                // 需要鉴权的接口
                authGroup.GET("/student/list", func(c *gin.Context) {
                        // 从上下文拿到登录用户信息
                        username, _ := c.Get("username")
                        userID, _ := c.Get("userID")
                        c.JSON(200, gin.H{
                                "msg":      "学生列表",
                                "username": username,
                                "userID":   userID,
                        })
                })
        }
        r.Run(":8080")
}
```

> 登录 handler 参考

```Go
func loginHandler(c *gin.Context) {
        // 模拟账号密码校验成功后生成token
        claims := jwt.MapClaims{
                "username": "admin",
                "userID":   1001,
                "exp":      time.Now().Add(time.Hour * 2).Unix(),
        }
        token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
        tokenStr, _ := token.SignedString([]byte("my-secret-999"))
        c.JSON(200, gin.H{"token": tokenStr})
}
```

### 测试请求示例

```HTTP
POST http://127.0.0.1:8080/login
Content-Type:application/json
{
  "username":"admin",
  "password":"123456"
}
```

拿到 token 之后访问受保护接口：

```HTTP
GET http://127.0.0.1:8080/api/student/list
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....
```

## 6\.JWT 原生缺陷

1. **无法主动失效 token**：token 一旦签发，没到 exp 过期时间，服务端无法拒绝。用户点击退出登录，JWT 本身做不到立刻失效。

2. payload 只是 base64 编码，不是加密，禁止存敏感信息。

3. token 字符串比较长，每次 http 请求都携带。

## 7\.Redis 配合 JWT 解决注销（黑名单方案）

> 这就是上一份学生系统 V3 的核心原理

❌旧版本（隐患：key是完整长token字符串，占用大量Redis内存）

```Go
func JWTMiddleware() gin.HandlerFunc {
        return func(c *gin.Context) {
                tokenStr := c.GetHeader("Authorization")
                // 第一步先查redis黑名单
                exist, _ := rdb.Exists(ctx, "jwt_black:"+tokenStr).Result()
                if exist > 0 {
                        c.AbortWithStatusJSON(401, gin.H{"msg":"token已注销，请重新登录"})
                        return
                }
                // ...后面继续解析jwt逻辑
        }
}
```

✅优化版本：使用`jti`（token唯一ID）做黑名单key，节省内存

```Go
// 1.签发JWT时，给RegisteredClaims设置JTI（uuid唯一字符串）
import "github.com/google/uuid"

type UserClaims struct {
        Username string `json:"username"`
        UserID   int    `json:"user_id"`
        jwt.RegisteredClaims
}

claims := UserClaims{
        Username: "admin",
        UserID:   1001,
        RegisteredClaims: jwt.RegisteredClaims{
                JTI:       uuid.NewString(), // jti token唯一id
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(2 * time.Hour)),
                IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
}

// 2.登出接口：存入黑名单，key用jti，过期时间和jwt保持一致
func logoutHandler(c *gin.Context) {
        tokenStr := c.GetHeader("Authorization")
        uc := &UserClaims{}
        _, err := jwt.ParseWithClaims(tokenStr, uc, func(token *jwt.Token) (interface{}, error) {
                return secret, nil
        })
        if err != nil {
                c.JSON(400, gin.H{"msg":"token非法"})
                return
        }
        // key：jwt_black:{jti}，设置过期时间和token过期剩余时间一致
        _ = rdb.Set(ctx, "jwt_black:"+uc.JTI, "1", uc.ExpiresAt.Sub(time.Now())).Err()
        c.JSON(200, gin.H{"msg":"退出成功"})
}

// 3.中间件：解析拿到jti之后，再查询黑名单
func JWTMiddleware() gin.HandlerFunc {
        return func(c *gin.Context) {
                tokenStr := c.GetHeader("Authorization")
                uc := &UserClaims{}
                tokenParse, err := jwt.ParseWithClaims(tokenStr, uc, func(token *jwt.Token) (interface{}, error) {
                        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                                return nil, fmt.Errorf("非法算法")
                        }
                        return secret, nil
                })
                if err != nil || !tokenParse.Valid {
                        c.AbortWithStatusJSON(401, gin.H{"msg":"鉴权失败"})
                        return
                }

                // 查询黑名单：使用短jti，而不是完整长token
                exist, _ := rdb.Exists(ctx, "jwt_black:"+uc.JTI).Result()
                if exist > 0 {
                        c.AbortWithStatusJSON(401, gin.H{"msg":"token已注销"})
                        return
                }

                c.Set("claims", uc)
                c.Next()
        }
}
```

> 黑名单局限性补充

1. 黑名单会破坏JWT完全无状态特性；

2. 建议AccessToken有效期设置短一点（15‑30min），减少黑名单存储压力；

3. Redis key设置TTL，自动清理过期黑名单记录，避免内存持续上涨。

伪代码片段（旧版）

```Go
func JWTMiddleware() gin.HandlerFunc {
        return func(c *gin.Context) {
                tokenStr := c.GetHeader("Authorization")
                // 第一步先查redis黑名单
                exist, _ := rdb.Exists(ctx, "jwt_black:"+tokenStr).Result()
                if exist > 0 {
                        c.AbortWithStatusJSON(401, gin.H{"msg":"token已注销，请重新登录"})
                        return
                }
                // ...后面继续解析jwt逻辑
        }
}
```

## 8\. 常见坑点总结

1. **jwt v4 和 v5 不兼容**：v5 解析返回 error 含义变化，import 不要导错包。

2. exp 是 Unix 时间**秒**，不是毫秒！写 time\.Now \(\)\.Unix \(\)，不要写 UnixMilli \(\)，否则 token 直接过期。

3. secret 密钥类型必须`[]byte`字符串直接转字节切片。

4. 中间件拦截之后，**必须 Abort**，否则 c\.Next \(\) 依然往下执行业务代码。

5. payload 不要存密码！base64 可以直接解码查看内容。

6. 不要把 secret 硬编码代码中，正式项目放到配置文件。

7. `Authorization`头部不要加`Bearer`前缀也可以，前后端约定好格式；很多项目约定`Bearer xxxxxx`，代码里要记得切割字符串。

> 如果使用 Bearer 格式示例：

```Go
tokenStr := c.GetHeader("Authorization")
// Bearer eyJhbGci....
if strings.HasPrefix(tokenStr, "Bearer ") {
        tokenStr = tokenStr[7:]
}
```

## 9\. 工业级双Token机制 AccessToken \+ RefreshToken

> 解决矛盾：AccessToken太短用户频繁登录；太长不安全。

概念说明：

1. **AccessToken\(JWT\)**：短期15‑30min，用于业务接口鉴权；

2. **RefreshToken**：长时效7天，**不使用JWT，存Redis，可主动删除**，仅用于换取新AccessToken。

简单流程伪代码：

```Go
// 登录成功返回两个令牌
loginResp := gin.H{
        "accessToken":  accessTokenStr,  // JWT短期
        "refreshToken": refreshTokenStr, // 随机uuid，存入redis，关联userID，设置7天过期
}

// /refresh 刷新接口：access过期，前端携带refreshToken
func refreshHandler(c *gin.Context) {
        var req struct {
                RefreshToken string `json:"refreshToken"`
        }
        _ = c.ShouldBindJSON(&req)

        // 查询redis，校验refreshToken是否存在
        userID, err := rdb.Get(ctx, "refresh:"+req.RefreshToken).Result()
        if err != nil {
                c.JSON(401, gin.H{"msg":"refreshToken失效，请重新登录"})
                return
        }

        // 生成全新accessToken返回
        newAccessToken, _ := GenerateToken(userID)
        c.JSON(200, gin.H{"accessToken": newAccessToken})
}

// logout登出：删除redis中的refreshToken，同时把accessToken jti加入黑名单
func logoutHandler(c *gin.Context) {
        // 删除refreshToken，同时access加入黑名单
}
```

> 特点：用户退出登录，直接删除Redis内RefreshToken，彻底失效，不需要等待AccessToken过期。

## 10\. 密钥安全规范

1. HS256密钥字节长度至少 **32字节（256bit）**，禁止弱密钥：`123456`、`admin`；

2. 禁止硬编码密钥写死代码，生产环境从环境变量 / 配置中心读取；

3. 密钥禁止提交git；

4. HS256适合单体；微服务场景优先RS256非对称加密（私钥签发、公钥校验）。

## 11\. Payload载荷存储最佳实践

✅允许存入：userID、username、role、jti、iat、exp；**体积小、非敏感身份标识**
❌禁止存入：

1. 密码、密码哈希、手机号、身份证号；payload仅base64编码，可以被解码查看；

2. 频繁动态变化状态：用户封禁状态、实时权限；即使JWT签名合法，业务依然要查询数据库做权限校验；

3. 大体积数据，会让token字符串过长，增大HTTP请求头开销。

> 重要：JWT签名校验只能保证载荷**没有被篡改**，**不能替代数据库业务权限校验**。

## 12\. 前端存储JWT安全建议

1. ❌ localStorage / sessionStorage：容易遭受XSS脚本窃取token；

2. ✅推荐：`HttpOnly + Secure + SameSite` Cookie存储token；浏览器JS无法读取cookie，抵御XSS；必须HTTPS，同时需要搭配CSRF‑Token防御CSRF攻击。

## 13\. 面试速记问答

1. Q：signature是不是secret密钥？
   A：不是。secret后端私有输入；signature是HMAC哈希输出结果，放在JWT第三段对外传输。secret永远不会出现在token字符串。

2. Q：为什么Payload不能存敏感信息？
   A：Payload只是base64url编码，**不是加密**，任何人拿到token可以解码看到全部内容；signature只防篡改，不能保密内容。

3. Q：JWT能不能做到用户立刻下线？
   A：原生JWT无状态，做不到；需要配合Redis黑名单 / 废弃RefreshToken，会引入状态存储。

4. Q：HS256和RS256怎么选？

- HS256对称加密：单体小项目，同一个secret加解密；密钥泄露全部token伪造。

- RS256非对称加密：**私钥签发token，公钥只做校验**；适合微服务，各个业务服务只持有公钥，安全性更高。

