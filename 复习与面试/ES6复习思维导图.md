# ES6复习思维导图

## 1. ES6核心特性
```
ES6 (ECMAScript 2015)
├── 语法增强
│   ├── let/const声明
│   ├── 解构赋值
│   ├── 模板字符串
│   ├── 展开运算符
│   └── 默认参数
├── 数据结构
│   ├── Symbol
│   ├── Set/WeakSet
│   ├── Map/WeakMap
│   └── 数组新方法
├── 异步编程
│   ├── Promise
│   ├── async/await
│   └── Generator
└── 模块化
    ├── import/export
    ├── 默认导出
    └── 命名导出
```

## 2. 变量声明
```
变量声明
├── let声明
│   ├── 块级作用域
│   ├── 暂时性死区
│   ├── 不允许重复声明
│   └── 不会变量提升
├── const声明
│   ├── 块级作用域
│   ├── 声明时必须初始化
│   ├── 基本类型不可变
│   └── 引用类型内容可变
└── var声明(ES5)
    ├── 函数作用域
    ├── 变量提升
    ├── 允许重复声明
    └── 全局对象属性
```

## 3. 解构赋值
```
解构赋值
├── 数组解构
│   ├── 基础用法
│   ├── 默认值
│   ├── 跳过元素
│   ├── 剩余元素
│   └── 嵌套解构
├── 对象解构
│   ├── 基础用法
│   ├── 重命名变量
│   ├── 默认值
│   ├── 嵌套解构
│   └── 计算属性名
└── 应用场景
    ├── 函数参数
    ├── 变量交换
    ├── 模块导入
    └── 遍历Map
```

## 4. 箭头函数
```
箭头函数
├── 语法特点
│   ├── 简洁语法
│   ├── 隐式返回
│   ├── 无function关键字
│   └── 参数简化
├── this绑定
│   ├── 不绑定this
│   ├── 继承父级this
│   ├── 不能用call/apply改变
│   └── 不能作为构造函数
├── 其他特性
│   ├── 没有arguments对象
│   ├── 不能使用new
│   ├── 没有prototype
│   └── 不能作为Generator
└── 使用场景
    ├── 回调函数
    ├── 数组方法
    ├── 事件处理
    └── 函数式编程
```

## 5. 模板字符串
```
模板字符串
├── 基础语法
│   ├── 反引号包围
│   ├── ${} 占位符
│   ├── 多行字符串
│   └── 原始字符串
├── 高级用法
│   ├── 嵌套模板
│   ├── 标签模板
│   ├── 原始字符串
│   └── 模板字符串函数
├── 优势
│   ├── 字符串拼接
│   ├── 多行文本
│   ├── HTML模板
│   └── 表达式嵌入
└── 应用场景
    ├── 动态生成HTML
    ├── SQL查询构建
    ├── 日志输出
    └── 国际化文本
```

## 6. 函数增强
```
函数增强
├── 默认参数
│   ├── 参数默认值
│   ├── 表达式默认值
│   ├── 函数调用默认值
│   └── 解构默认值
├── 剩余参数
│   ├── ...args语法
│   ├── 收集剩余参数
│   ├── 替代arguments
│   └── 必须是最后一个参数
├── 展开运算符
│   ├── 数组展开
│   ├── 对象展开
│   ├── 函数调用展开
│   └── 字符串展开
└── 函数名属性
    ├── name属性
    ├── 匿名函数
    └── 绑定函数名称
```

## 7. 对象增强
```
对象增强
├── 属性简写
│   ├── 属性名简写
│   ├── 方法简写
│   └── 计算属性名
├── 对象方法
│   ├── Object.assign()
│   ├── Object.keys()
│   ├── Object.values()
│   ├── Object.entries()
│   ├── Object.is()
│   └── Object.setPrototypeOf()
├── 属性描述符
│   ├── 可枚举性
│   ├── 可配置性
│   ├── 可写性
│   └── getter/setter
└── Symbol属性
    ├── Symbol属性键
    ├── 不可枚举
    ├── 唯一标识
    └── 内置Symbol
```

## 8. 数组增强
```
数组方法
├── 查找方法
│   ├── find()
│   ├── findIndex()
│   ├── findLast()
│   └── findLastIndex()
├── 填充方法
│   ├── fill()
│   ├── copyWithin()
│   └── Array.from()
├── 判断方法
│   ├── includes()
│   ├── Array.isArray()
│   └── every()/some()
├── 迭代方法
│   ├── entries()
│   ├── keys()
│   ├── values()
│   └── for...of循环
└── 其他方法
    ├── flat()
    ├── flatMap()
    ├── Array.of()
    └── 空位处理
```

## 9. 新增数据结构
```
新数据结构
├── Set
│   ├── 唯一值集合
│   ├── add/delete/has
│   ├── clear/size
│   ├── 遍历方法
│   └── 数组去重
├── WeakSet
│   ├── 弱引用
│   ├── 只存储对象
│   ├── 不可遍历
│   └── 垃圾回收
├── Map
│   ├── 键值对集合
│   ├── 任意类型键
│   ├── set/get/has/delete
│   ├── clear/size
│   └── 遍历方法
└── WeakMap
    ├── 弱引用键
    ├── 键必须是对象
    ├── 不可遍历
    └── 私有属性实现
```

## 10. Symbol类型
```
Symbol
├── 基本特性
│   ├── 唯一标识符
│   ├── 不可变
│   ├── 原始类型
│   └── typeof为"symbol"
├── 创建方式
│   ├── Symbol()
│   ├── Symbol.for()
│   ├── Symbol.keyFor()
│   └── 描述参数
├── 内置Symbol
│   ├── Symbol.iterator
│   ├── Symbol.toStringTag
│   ├── Symbol.hasInstance
│   ├── Symbol.toPrimitive
│   └── Symbol.species
└── 应用场景
    ├── 对象属性键
    ├── 私有属性
    ├── 常量定义
    └── 元编程
```

## 11. 异步编程
```
异步编程
├── Promise
│   ├── 三种状态
│   │   ├── pending
│   │   ├── fulfilled
│   │   └── rejected
│   ├── 基础用法
│   │   ├── Promise构造函数
│   │   ├── then/catch/finally
│   │   └── 链式调用
│   ├── 静态方法
│   │   ├── Promise.resolve()
│   │   ├── Promise.reject()
│   │   ├── Promise.all()
│   │   ├── Promise.race()
│   │   ├── Promise.allSettled()
│   │   └── Promise.any()
│   └── 错误处理
├── async/await
│   ├── 基于Promise
│   ├── 同步写法
│   ├── 错误处理
│   ├── 并发执行
│   └── 循环中使用
└── Generator
    ├── function*语法
    ├── yield关键字
    ├── next()方法
    ├── 迭代器协议
    └── 异步流程控制
```

## 12. 模块化
```
模块化
├── 导出方式
│   ├── 命名导出
│   │   ├── export声明
│   │   ├── export列表
│   │   └── 重命名导出
│   ├── 默认导出
│   │   ├── export default
│   │   ├── 匿名默认导出
│   │   └── 一个模块一个默认
│   └── 混合导出
├── 导入方式
│   ├── 命名导入
│   │   ├── import {name}
│   │   ├── 重命名导入
│   │   └── 部分导入
│   ├── 默认导入
│   │   ├── import name
│   │   └── 自定义名称
│   ├── 全部导入
│   │   ├── import * as
│   │   └── 命名空间导入
│   └── 动态导入
│       ├── import()函数
│       ├── 返回Promise
│       └── 条件导入
├── 特性
│   ├── 静态结构
│   ├── 编译时确定
│   ├── 严格模式
│   ├── 顶层this为undefined
│   └── 自动去重
└── 与CommonJS区别
    ├── 语法差异
    ├── 加载时机
    ├── 缓存机制
    └── 循环依赖处理
```

## 13. 迭代器与生成器
```
迭代器与生成器
├── 迭代器协议
│   ├── Symbol.iterator
│   ├── next()方法
│   ├── {value, done}
│   └── 自定义迭代器
├── 可迭代对象
│   ├── Array
│   ├── String
│   ├── Map/Set
│   ├── arguments
│   └── NodeList
├── for...of循环
│   ├── 遍历可迭代对象
│   ├── 支持break/continue
│   ├── 异步迭代
│   └── 与for...in区别
└── Generator生成器
    ├── function*声明
    ├── yield表达式
    ├── 暂停/恢复执行
    ├── 双向通信
    ├── 异步流程控制
    ├── 状态机
    └── 惰性求值
```

## 14. 类与继承
```
类与继承
├── 类定义
│   ├── class声明
│   ├── class表达式
│   ├── 构造函数
│   ├── 实例方法
│   ├── 静态方法
│   └── 访问器属性
├── 继承
│   ├── extends关键字
│   ├── super调用
│   ├── 方法重写
│   ├── 静态方法继承
│   └── 原型链
├── 私有属性
│   ├── #私有字段
│   ├── #私有方法
│   ├── 静态私有
│   └── WeakMap实现
└── 装饰器(提案)
    ├── 类装饰器
    ├── 方法装饰器
    ├── 属性装饰器
    └── 参数装饰器
```

## 15. Proxy与Reflect
```
Proxy与Reflect
├── Proxy代理
│   ├── 拦截对象操作
│   ├── handler处理器
│   ├── 13种陷阱
│   │   ├── get/set
│   │   ├── has/deleteProperty
│   │   ├── ownKeys/getOwnPropertyDescriptor
│   │   ├── defineProperty/preventExtensions
│   │   ├── getPrototypeOf/setPrototypeOf
│   │   ├── isExtensible/apply
│   │   └── construct
│   └── 应用场景
│       ├── 数据绑定
│       ├── 属性验证
│       ├── 函数重载
│       └── 撤销代理
└── Reflect反射
    ├── 统一API
    ├── 返回布尔值
    ├── 替代Object方法
    ├── 配合Proxy使用
    └── 13个静态方法
```

## 16. 正则增强
```
正则增强
├── 新修饰符
│   ├── u修饰符(Unicode)
│   ├── y修饰符(sticky)
│   ├── s修饰符(dotAll)
│   └── 命名捕获组
├── 新方法
│   ├── String.prototype.matchAll()
│   ├── String.prototype.replaceAll()
│   └── 后行断言
├── Unicode支持
│   ├── 码点表示\u{xxxxx}
│   ├── Unicode属性转义
│   ├── 大括号表示法
│   └── 正规化
└── 其他特性
    ├── 先行断言/后行断言
    ├── 非捕获组
    ├── 贪婪/非贪婪匹配
    └── 边界匹配
```

## 17. 数值扩展
```
数值扩展
├── Number对象
│   ├── Number.isFinite()
│   ├── Number.isNaN()
│   ├── Number.parseInt()
│   ├── Number.parseFloat()
│   ├── Number.isInteger()
│   ├── Number.isSafeInteger()
│   ├── Number.EPSILON
│   ├── Number.MAX_SAFE_INTEGER
│   └── Number.MIN_SAFE_INTEGER
├── 数值表示
│   ├── 二进制0b/0B
│   ├── 八进制0o/0O
│   ├── 指数运算符**
│   └── 数值分隔符_
└── Math对象
    ├── Math.trunc()
    ├── Math.sign()
    ├── Math.cbrt()
    ├── Math.hypot()
    ├── 三角函数方法
    ├── 对数方法
    └── 双精度浮点数
```

## 18. 字符串扩展
```
字符串扩展
├── 新方法
│   ├── String.fromCodePoint()
│   ├── String.raw()
│   ├── codePointAt()
│   ├── normalize()
│   ├── includes()
│   ├── startsWith()
│   ├── endsWith()
│   ├── repeat()
│   ├── padStart()
│   ├── padEnd()
│   ├── trimStart()
│   └── trimEnd()
├── Unicode支持
│   ├── 四字节字符
│   ├── 码点表示
│   ├── 字符串遍历
│   └── 正规化
├── 模板字符串
│   ├── 多行字符串
│   ├── 变量插值
│   ├── 标签模板
│   └── 原始模板
└── 正则相关
    ├── 字符串匹配
    ├── 替换功能
    └── Unicode模式
```

## 19. 国际化API
```
国际化API
├── Intl对象
│   ├── Intl.Collator
│   ├── Intl.DateTimeFormat
│   ├── Intl.NumberFormat
│   ├── Intl.RelativeTimeFormat
│   ├── Intl.ListFormat
│   ├── Intl.Locale
│   └── Intl.PluralRules
├── 本地化
│   ├── 语言标签
│   ├── 地区设置
│   ├── 排序规则
│   └── 数字格式化
├── 日期时间
│   ├── 日期格式化
│   ├── 时区处理
│   ├── 相对时间
│   └── 日历系统
└── 应用场景
    ├── 多语言网站
    ├── 电商平台
    ├── 金融应用
    └── 社交应用
```

## 20. 性能优化与最佳实践
```
性能优化
├── 代码优化
│   ├── 使用const/let
│   ├── 箭头函数适度使用
│   ├── 解构赋值优化
│   ├── 模板字符串性能
│   └── 避免过度解构
├── 异步优化
│   ├── Promise并行执行
│   ├── async/await错误处理
│   ├── 避免回调地狱
│   └── 生成器流程控制
├── 模块化优化
│   ├── Tree Shaking
│   ├── 按需导入
│   ├── 动态导入
│   └── 模块预加载
└── 兼容性处理
    ├── Babel转译
    ├── Polyfill填充
    ├── 特性检测
    └── 渐进增强
```
