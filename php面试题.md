1.依次写出下列输出的值，并说明为什么会输出这样的值。
$a = 5;
function b() {
    static $a = 0;
    return $a++;
}
echo $a;echo $a++;echo b();echo b();

**5,5,0,1.$a++表示先引用后增加**

2.下面代码片段输出什么？
echo count('432') + count(false);

**2**

3.下面代码输出什么？
$a = 0;echo isset($a);echo empty($a);echo is_null($a);

**1，1**

4.找出'/var'文件夹下所有文件名称等于'test'的文件，并输出文件的绝对路径。

5.编写程序，要求输出菲波那切数列第n个数的值。菲波那切数列：第1个数等于1，第2个数等于1，后面第n个数等于第n-1个数加第n-2个数的和。

6.秒杀商品的程序的设计，如何保障秒杀活动的正常进行？

7.谈谈对面向对象编程思想的理解，有哪些特性？

8.CI，ThinkPHP等框架路由解析的方式？有何不同？

9.抽象类，接口的区别

10.如何保证接口的安全性？如何解决有人恶意的向接口疯狂请求？

11.Mysql相关。假如有一张成绩表，字段有学生姓名，课程，成绩。请获得各课程排名前10的学生的成绩。

**select * from score group by course order by score limit 0,10;**

12.Mysql相关。假如有一张用户表，字段有用户名，注册时间。请获得注册时间第二大的用户数据。

**select COUNT(username),created_time from user GROUP BY created_time ORDER BY COUNT(username) DESC;**

13.冒泡排序

1)从小到大

$demo_array = array(23,15,43,25,54,2,6,82,11,5,21,32,65);

// 第一层for循环可以理解为从数组中键为0开始循环到最后一个

    for ($i=0;$i<count($demo_array);$i++) {

    // 第二层将从键为$i的地方循环到数组最后

    for ($j=$i+1;$j<count($demo_array);$j++) {

        // 比较数组中相邻两个值的大小

        if ($demo_array[$i] > $demo_array[$j]) {

            $tmp            = $demo_array[$i]; // 这里的tmp是临时变量

            $demo_array[$i] = $demo_array[$j]; // 第一次更换位置

            $demo_array[$j] = $tmp;            // 完成位置互换

        }

    }

}

// 打印结果集

var_dump($demo_array);

2)从大到小

// 这里以一维数组做演示

$demo_array = array(23,15,43,25,54,2,6,82,11,5,21,32,65);

// 第一层for循环可以理解为从数组中键为0开始循环到最后一个

    for ($i=0;$i<count($demo_array);$i++) {

    // 第二层将从键为$i的地方循环到数组最后

    for ($j=$i+1;$j<count($demo_array);$j++) {

        // 比较数组中相邻两个值的大小

        if ($demo_array[$i] < $demo_array[$j]) {

            $tmp            = $demo_array[$i]; // 这里的tmp是临时变量

            $demo_array[$i] = $demo_array[$j]; // 第一次更换位置

            $demo_array[$j] = $tmp;            // 完成位置互换

        }

    }

}

// 打印结果集

var_dump($demo_array);



14.用 php 抓取 https 加密的链接