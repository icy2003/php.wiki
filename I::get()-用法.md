该方法用于获取值，使用“.”来划分层级

注意：以下提到的所有获取方式可以混搭使用

引用和定义：
```php
use icy2003/php/I;
public static function get($mixed, $keyString, $defaultValue = null)
```

### 获取任意层级数组的值

```php
$array = [
    'a' => [
        [ 'b' => 'c' ]
    ]
];

$res = I::get($array, 'a.b'); // $res 的值为 'c'
```

### 获取字符串或数字某个位置的字符

```php
$string = 'abcd';
$res = I::get($string, 2); // $res 的值为 'c'
```

PHP 常常会把数字当字符串处理，因此，一般来说会将“字符”、“整数”、“浮点数”三大类型统一认为是“字符”类型

### 获取任意层级对象的值

- 获取多层级的对象类似于**不带参**的链式操作
- 优先查找 `get` 方法，如 `abc` 会查找 `getAbc`方法
- 然后查找公有属性
- 如果没有公有属性，则尝试用魔术方法获取属性（多见于各类框架）
- 找方法时，下划线会被删除，而属性不会，如：`getAbCd` 方法和 `ab_cd` 属性

```php
class Test{
    public function getHeLlo(){
        return new Test2();
    }
}
class Test2{
    public $worl_d = [
        'name' => 'icy2003',
    ];
}
$test = new Test();
$res = I::get($test, 'he_llo.worl_d.name.1'); // $res 的值为 'c'
```

### $defaultValue

当尝试获取值却没有值（即 `null`）时，将返回 `$defaultValue`

### 三元操作符

当 `$mixed` 为布尔值时等价于三元操作符

### 匿名函数

当 `$mixed` 匿名函数时，返回值就是该匿名函数的执行结果，后面两个参数分别表示在返回值为“真”值和“假”值时会执行的操作。

```php
$i = 1;
// $res 值为 'a'; $i 值为 2;
$res = I::get(function () {
    return 'a';
}, function () use (&$i) {
    $i++;
}, function () use (&$i) {
    $i--;
});
```
```php
$i = 1;
// $res 值为 ''; $i 值为 0;
$res = I::get(function () {
    return '';
}, function () use (&$i) {
    $i++;
}, function () use (&$i) {
    $i--;
});
```

### 特殊情况

当 `$mixed` 为数组，`$keyString` 为匿名函数时，等价于将 `$mixed` 传入匿名函数计算值

```php
// $res 值为 2
$res = I::get([1, 2], function($array){
    return count($array);
});
```

### 其他

`$mixed` 为资源和 null 时，只有 `$defaultValue` 有效，这样做的目的是为了容错