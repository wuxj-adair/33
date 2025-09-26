# JavaScript设计模式面试准备指南

## 目录
1. [设计模式基础概念](#设计模式基础概念)
2. [创建型模式](#创建型模式)
3. [结构型模式](#结构型模式)
4. [行为型模式](#行为型模式)
5. [JavaScript特有模式](#javascript特有模式)
6. [异步编程模式](#异步编程模式)
7. [前端框架中的模式](#前端框架中的模式)
8. [性能优化模式](#性能优化模式)
9. [实际项目应用](#实际项目应用)
10. [综合应用题](#综合应用题)

---

## 设计模式基础概念

### Q1: 什么是设计模式？为什么要使用设计模式？

**答案：**
设计模式是在软件设计中针对经常出现的问题的典型解决方案，是前人工作智慧的结晶。

**使用设计模式的原因：**
- **代码复用性**：提供成熟的解决方案，避免重复造轮子
- **代码可读性**：统一的设计语言，便于团队协作
- **系统可扩展性**：遵循开闭原则，易于功能扩展
- **降低耦合度**：模块间依赖关系清晰，便于维护

**设计原则（SOLID）：**
```javascript
// 单一职责原则 - 一个类只负责一个功能领域
class UserService {
  getUser(id) { /* 只负责获取用户 */ }
}

class UserValidator {
  validate(user) { /* 只负责验证用户数据 */ }
}
```

**知识链：** 软件工程 → 代码质量 → 设计原则 → 设计模式 → 具体应用

### Q2: JavaScript设计模式与其他语言有什么不同？

**答案：**
JavaScript作为动态语言，在设计模式实现上有其特殊性：

**JavaScript特性对设计模式的影响：**
- **函数是一等公民**：可以作为参数传递，简化策略模式等实现
- **原型链继承**：不同于类继承，影响模式的实现方式
- **闭包特性**：天然支持封装，简化模块模式实现
- **动态性**：运行时可修改对象，灵活性更高

```javascript
// JavaScript中的策略模式 - 利用函数作为一等公民
const strategies = {
  A: (salary) => salary * 4,
  B: (salary) => salary * 3,
  C: (salary) => salary * 2
};

const calculateBonus = (level, salary) => strategies[level](salary);
```

**知识链：** 语言特性 → 实现方式 → 模式适配 → 实际应用

---

## 创建型模式

### Q3: 请实现一个单例模式，并说明其应用场景？

**答案：**
单例模式确保一个类只有一个实例，并提供全局访问点。

**实现方式对比：**

```javascript
// 1. 懒汉式单例（推荐）
class Singleton {
  constructor() {
    if (Singleton.instance) {
      return Singleton.instance;
    }
    Singleton.instance = this;
    return this;
  }
  
  static getInstance() {
    if (!Singleton.instance) {
      Singleton.instance = new Singleton();
    }
    return Singleton.instance;
  }
}

// 2. 模块化单例（JavaScript推荐）
const DatabaseConnection = (function() {
  let instance;
  
  function createInstance() {
    return {
      connect: () => console.log('数据库连接已建立'),
      query: (sql) => console.log(`执行SQL: ${sql}`)
    };
  }
  
  return {
    getInstance: function() {
      if (!instance) {
        instance = createInstance();
      }
      return instance;
    }
  };
})();

// 使用示例
const db1 = DatabaseConnection.getInstance();
const db2 = DatabaseConnection.getInstance();
console.log(db1 === db2); // true
```

**应用场景：**
- 全局状态管理器
- 数据库连接池
- 日志记录器
- 缓存管理器

**知识链：** 实例控制 → 全局访问 → 资源管理 → 性能优化

### Q4: 工厂模式有几种类型？请举例说明？

**答案：**
工厂模式主要有三种类型：简单工厂、工厂方法、抽象工厂。

```javascript
// 1. 简单工厂模式
class SimpleFactory {
  static createProduct(type) {
    switch(type) {
      case 'A': return new ProductA();
      case 'B': return new ProductB();
      default: throw new Error('未知产品类型');
    }
  }
}

// 2. 工厂方法模式
class Creator {
  factoryMethod() {
    throw new Error('子类必须实现factoryMethod');
  }
  
  operation() {
    const product = this.factoryMethod();
    return product.use();
  }
}

class ConcreteCreatorA extends Creator {
  factoryMethod() {
    return new ProductA();
  }
}

// 3. 抽象工厂模式 - 用于创建产品族
class GUIFactory {
  createButton() { throw new Error('必须实现'); }
  createCheckbox() { throw new Error('必须实现'); }
}

class WindowsFactory extends GUIFactory {
  createButton() { return new WindowsButton(); }
  createCheckbox() { return new WindowsCheckbox(); }
}

class MacFactory extends GUIFactory {
  createButton() { return new MacButton(); }
  createCheckbox() { return new MacCheckbox(); }
}
```

**应用场景：**
- React组件创建
- HTTP请求库的不同适配器
- 数据库驱动选择
- UI组件库的主题切换

**知识链：** 对象创建 → 类型抽象 → 扩展性设计 → 框架应用

---

## 结构型模式

### Q5: 装饰器模式在JavaScript中如何实现？与ES6装饰器有什么关系？

**答案：**
装饰器模式允许向对象动态添加行为，而不改变其结构。

```javascript
// 1. 传统装饰器模式实现
class Coffee {
  cost() { return 10; }
  description() { return 'Simple coffee'; }
}

class CoffeeDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }
  
  cost() { return this.coffee.cost(); }
  description() { return this.coffee.description(); }
}

class MilkDecorator extends CoffeeDecorator {
  cost() { return this.coffee.cost() + 2; }
  description() { return this.coffee.description() + ', milk'; }
}

class SugarDecorator extends CoffeeDecorator {
  cost() { return this.coffee.cost() + 1; }
  description() { return this.coffee.description() + ', sugar'; }
}

// 使用
let coffee = new Coffee();
coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);
console.log(coffee.cost()); // 13
console.log(coffee.description()); // Simple coffee, milk, sugar

// 2. 函数式装饰器
function logDecorator(target, name, descriptor) {
  const originalMethod = descriptor.value;
  descriptor.value = function(...args) {
    console.log(`调用方法: ${name}`);
    return originalMethod.apply(this, args);
  };
  return descriptor;
}

class UserService {
  @logDecorator
  getUser(id) {
    return `用户${id}`;
  }
}

// 3. 高阶函数装饰器
function timing(fn) {
  return function(...args) {
    const start = performance.now();
    const result = fn.apply(this, args);
    const end = performance.now();
    console.log(`执行时间: ${end - start}ms`);
    return result;
  };
}

const timedFunction = timing(function(n) {
  return Array(n).fill(0).reduce((a, b) => a + b, 0);
});
```

**与ES6装饰器的关系：**
- ES6装饰器是装饰器模式的语言级支持
- 提供更简洁的语法糖
- 主要用于类和类成员的装饰

**应用场景：**
- 日志记录
- 权限控制
- 缓存功能
- 性能监控
- React高阶组件

**知识链：** 对象包装 → 功能增强 → AOP编程 → 框架应用

### Q6: 代理模式的实现方式有哪些？ES6 Proxy有什么优势？

**答案：**
代理模式为其他对象提供一个代理以控制对这个对象的访问。

```javascript
// 1. 传统代理模式
class Image {
  constructor(filename) {
    this.filename = filename;
    this.loadFromDisk();
  }
  
  loadFromDisk() {
    console.log(`Loading ${this.filename}`);
  }
  
  display() {
    console.log(`Displaying ${this.filename}`);
  }
}

class ImageProxy {
  constructor(filename) {
    this.filename = filename;
    this.image = null;
  }
  
  display() {
    if (!this.image) {
      this.image = new Image(this.filename);
    }
    this.image.display();
  }
}

// 2. ES6 Proxy实现
function createProxy(target) {
  return new Proxy(target, {
    get(target, property) {
      console.log(`访问属性: ${property}`);
      return target[property];
    },
    
    set(target, property, value) {
      console.log(`设置属性: ${property} = ${value}`);
      if (property === 'age' && value < 0) {
        throw new Error('年龄不能为负数');
      }
      target[property] = value;
      return true;
    }
  });
}

const user = createProxy({ name: 'John', age: 30 });
user.name; // 访问属性: name
user.age = 25; // 设置属性: age = 25

// 3. 缓存代理
function createCacheProxy(fn) {
  const cache = new Map();
  
  return new Proxy(fn, {
    apply(target, thisArg, args) {
      const key = args.toString();
      if (cache.has(key)) {
        console.log('从缓存返回');
        return cache.get(key);
      }
      
      const result = target.apply(thisArg, args);
      cache.set(key, result);
      return result;
    }
  });
}

const expensiveFunction = createCacheProxy(function(n) {
  console.log('执行复杂计算');
  return n * n;
});
```

**ES6 Proxy优势：**
- 可以拦截和自定义操作（属性查找、赋值、枚举、函数调用等）
- 更强大的元编程能力
- 性能更好（相比Object.defineProperty）
- 支持数组变化监听

**应用场景：**
- Vue3响应式系统
- 图片懒加载
- 权限控制
- API请求缓存
- 数据验证

**知识链：** 访问控制 → 懒加载 → 缓存优化 → 响应式系统

---

## 行为型模式

### Q7: 观察者模式和发布-订阅模式有什么区别？请分别实现？

**答案：**
虽然都是用于对象间通信，但两者在实现和解耦程度上有区别。

**区别对比：**
| 特性 | 观察者模式 | 发布-订阅模式 |
|------|------------|---------------|
| 耦合度 | 主题与观察者直接依赖 | 通过消息中心解耦 |
| 灵活性 | 较低 | 更高 |
| 实现复杂度 | 简单 | 相对复杂 |
| 消息类型 | 单一 | 支持多种消息类型 |

```javascript
// 1. 观察者模式实现
class Subject {
  constructor() {
    this.observers = [];
  }
  
  attach(observer) {
    this.observers.push(observer);
  }
  
  detach(observer) {
    this.observers = this.observers.filter(obs => obs !== observer);
  }
  
  notify(data) {
    this.observers.forEach(observer => observer.update(data));
  }
}

class Observer {
  constructor(name) {
    this.name = name;
  }
  
  update(data) {
    console.log(`${this.name} 收到更新: ${data}`);
  }
}

// 使用
const subject = new Subject();
const observer1 = new Observer('观察者1');
const observer2 = new Observer('观察者2');

subject.attach(observer1);
subject.attach(observer2);
subject.notify('状态改变'); // 两个观察者都会收到通知

// 2. 发布-订阅模式实现
class EventBus {
  constructor() {
    this.events = {};
  }
  
  subscribe(event, callback) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(callback);
    
    // 返回取消订阅函数
    return () => {
      this.events[event] = this.events[event].filter(cb => cb !== callback);
    };
  }
  
  publish(event, data) {
    if (this.events[event]) {
      this.events[event].forEach(callback => callback(data));
    }
  }
  
  unsubscribe(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(cb => cb !== callback);
    }
  }
}

// 使用
const eventBus = new EventBus();

const unsubscribe1 = eventBus.subscribe('userLogin', (user) => {
  console.log(`用户 ${user.name} 登录了`);
});

const unsubscribe2 = eventBus.subscribe('userLogin', (user) => {
  console.log(`记录日志: ${user.name} 在 ${new Date()} 登录`);
});

eventBus.publish('userLogin', { name: 'John', id: 1 });

// 取消订阅
unsubscribe1();
```

**应用场景：**
- **观察者模式**：MVC架构、Vue响应式数据
- **发布-订阅模式**：事件系统、消息队列、React的事件机制

**知识链：** 对象通信 → 解耦设计 → 事件系统 → 框架应用

### Q8: 策略模式如何避免大量的if-else语句？请举例说明？

**答案：**
策略模式定义算法族，分别封装起来，让它们之间可以互相替换。

```javascript
// 传统if-else方式（不推荐）
function calculatePrice(type, price) {
  if (type === 'vip') {
    return price * 0.8;
  } else if (type === 'member') {
    return price * 0.9;
  } else if (type === 'guest') {
    return price;
  }
  // 添加新类型需要修改这个函数
}

// 策略模式实现
class PriceStrategy {
  calculate(price) {
    throw new Error('子类必须实现calculate方法');
  }
}

class VIPStrategy extends PriceStrategy {
  calculate(price) {
    return price * 0.8;
  }
}

class MemberStrategy extends PriceStrategy {
  calculate(price) {
    return price * 0.9;
  }
}

class GuestStrategy extends PriceStrategy {
  calculate(price) {
    return price;
  }
}

class PriceCalculator {
  constructor(strategy) {
    this.strategy = strategy;
  }
  
  setStrategy(strategy) {
    this.strategy = strategy;
  }
  
  calculate(price) {
    return this.strategy.calculate(price);
  }
}

// 更简洁的JavaScript实现
const priceStrategies = {
  vip: price => price * 0.8,
  member: price => price * 0.9,
  guest: price => price
};

function calculatePrice(type, price) {
  const strategy = priceStrategies[type];
  return strategy ? strategy(price) : price;
}

// 表单验证策略模式
class Validator {
  constructor() {
    this.strategies = {};
    this.errors = [];
  }
  
  addStrategy(name, strategy) {
    this.strategies[name] = strategy;
  }
  
  validate(data, rules) {
    this.errors = [];
    
    for (let field in rules) {
      const ruleList = rules[field];
      const value = data[field];
      
      ruleList.forEach(rule => {
        const [strategyName, errorMsg] = rule.split(':');
        const strategy = this.strategies[strategyName];
        
        if (strategy && !strategy(value)) {
          this.errors.push(`${field}: ${errorMsg}`);
        }
      });
    }
    
    return this.errors.length === 0;
  }
}

// 注册验证策略
const validator = new Validator();
validator.addStrategy('notEmpty', value => value && value.trim() !== '');
validator.addStrategy('minLength', value => value && value.length >= 6);
validator.addStrategy('isEmail', value => /\S+@\S+\.\S+/.test(value));

// 使用
const userData = { username: 'john', email: 'john@example.com', password: '123' };
const rules = {
  username: ['notEmpty:用户名不能为空'],
  email: ['notEmpty:邮箱不能为空', 'isEmail:邮箱格式不正确'],
  password: ['notEmpty:密码不能为空', 'minLength:密码至少6位']
};

const isValid = validator.validate(userData, rules);
if (!isValid) {
  console.log(validator.errors);
}
```

**优势：**
- 消除条件语句
- 易于扩展新策略
- 策略可以在运行时切换
- 符合开闭原则

**应用场景：**
- 支付方式选择
- 排序算法切换
- 表单验证规则
- 价格计算策略
- 文件上传策略

**知识链：** 算法封装 → 运行时切换 → 扩展性设计 → 业务解耦

---

## JavaScript特有模式

### Q9: 模块模式的发展历程是什么？各有什么特点？

**答案：**
JavaScript模块模式经历了从无模块到现代ES6模块的演进过程。

**发展历程：**

```javascript
// 1. 命名空间模式（早期）
var MyApp = MyApp || {};
MyApp.utils = {
  formatDate: function(date) {
    return date.toLocaleDateString();
  }
};

// 2. IIFE模块模式（立即执行函数表达式）
var Calculator = (function() {
  var PI = 3.14159;  // 私有变量
  
  function add(a, b) {  // 私有方法
    return a + b;
  }
  
  return {  // 公共接口
    sum: add,
    area: function(r) {
      return PI * r * r;
    }
  };
})();

// 3. CommonJS模块（Node.js）
// math.js
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

module.exports = {
  add: add,
  multiply: multiply
};

// main.js
const math = require('./math');
console.log(math.add(2, 3));

// 4. AMD模块（RequireJS）
define(['jquery', 'utils'], function($, utils) {
  function doSomething() {
    utils.log('AMD模块加载');
  }
  
  return {
    doSomething: doSomething
  };
});

// 5. UMD模块（通用模块定义）
(function (root, factory) {
  if (typeof define === 'function' && define.amd) {
    define([], factory);  // AMD
  } else if (typeof module === 'object' && module.exports) {
    module.exports = factory();  // CommonJS
  } else {
    root.MyModule = factory();  // 浏览器全局变量
  }
}(typeof self !== 'undefined' ? self : this, function () {
  function MyModule() {
    // 模块代码
  }
  
  return MyModule;
}));

// 6. ES6模块（现代标准）
// math.js
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}

export default function calculate(operation, a, b) {
  switch (operation) {
    case 'add': return add(a, b);
    case 'multiply': return multiply(a, b);
    default: return 0;
  }
}

// main.js
import calculate, { add, PI } from './math.js';
import * as math from './math.js';

console.log(add(2, 3));
console.log(calculate('add', 2, 3));
```

**特点对比：**

| 模式 | 优点 | 缺点 | 应用场景 |
|------|------|------|----------|
| 命名空间 | 简单易懂 | 全局污染、无私有成员 | 简单脚本 |
| IIFE | 真正私有、立即执行 | 不能动态加载 | 单个模块封装 |
| CommonJS | 同步加载、简单语法 | 不适合浏览器 | Node.js服务端 |
| AMD | 异步加载、依赖管理 | 语法复杂 | 浏览器端复杂应用 |
| ES6 | 静态分析、Tree Shaking | 需要编译转换 | 现代Web应用 |

**知识链：** 代码组织 → 依赖管理 → 模块化规范 → 构建工具集成

### Q10: 防抖和节流的实现原理是什么？应用场景有哪些？

**答案：**
防抖和节流都是用来控制函数执行频率的技术，但机制不同。

```javascript
// 1. 防抖实现（debounce）- 延迟执行，如果在延迟期间再次触发则重新计时
function debounce(func, delay) {
  let timeoutId;
  
  return function(...args) {
    const context = this;
    
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      func.apply(context, args);
    }, delay);
  };
}

// 立即执行版本的防抖
function debounceImmediate(func, delay) {
  let timeoutId;
  let isImmediate = true;
  
  return function(...args) {
    const context = this;
    
    if (isImmediate) {
      func.apply(context, args);
      isImmediate = false;
    }
    
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      isImmediate = true;
    }, delay);
  };
}

// 2. 节流实现（throttle）- 限制执行频率
function throttle(func, delay) {
  let lastTime = 0;
  
  return function(...args) {
    const context = this;
    const now = Date.now();
    
    if (now - lastTime >= delay) {
      func.apply(context, args);
      lastTime = now;
    }
  };
}

// 时间戳 + 定时器版本的节流
function throttleComplete(func, delay) {
  let timeoutId;
  let lastTime = 0;
  
  return function(...args) {
    const context = this;
    const now = Date.now();
    const remaining = delay - (now - lastTime);
    
    if (remaining <= 0) {
      if (timeoutId) {
        clearTimeout(timeoutId);
        timeoutId = null;
      }
      func.apply(context, args);
      lastTime = now;
    } else if (!timeoutId) {
      timeoutId = setTimeout(() => {
        func.apply(context, args);
        lastTime = Date.now();
        timeoutId = null;
      }, remaining);
    }
  };
}

// 3. 实际应用示例
class SearchBox {
  constructor() {
    this.searchInput = document.getElementById('search');
    this.init();
  }
  
  init() {
    // 搜索防抖 - 停止输入后再搜索
    const debouncedSearch = debounce(this.handleSearch.bind(this), 300);
    this.searchInput.addEventListener('input', debouncedSearch);
    
    // 滚动节流 - 限制滚动事件处理频率
    const throttledScroll = throttle(this.handleScroll.bind(this), 100);
    window.addEventListener('scroll', throttledScroll);
  }
  
  handleSearch(event) {
    const query = event.target.value;
    console.log('搜索:', query);
    // 发送搜索请求
    this.search(query);
  }
  
  handleScroll() {
    console.log('滚动位置:', window.scrollY);
    // 处理滚动逻辑，如懒加载
  }
  
  async search(query) {
    if (!query.trim()) return;
    
    try {
      const response = await fetch(`/api/search?q=${query}`);
      const results = await response.json();
      this.displayResults(results);
    } catch (error) {
      console.error('搜索失败:', error);
    }
  }
  
  displayResults(results) {
    // 显示搜索结果
    console.log('搜索结果:', results);
  }
}

// 4. React Hook版本
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);
  
  return debouncedValue;
}

function useThrottle(value, delay) {
  const [throttledValue, setThrottledValue] = useState(value);
  const lastRun = useRef(Date.now());
  
  useEffect(() => {
    const handler = setTimeout(() => {
      if (Date.now() - lastRun.current >= delay) {
        setThrottledValue(value);
        lastRun.current = Date.now();
      }
    }, delay - (Date.now() - lastRun.current));
    
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);
  
  return throttledValue;
}
```

**应用场景对比：**

| 技术 | 应用场景 | 原理 | 特点 |
|------|----------|------|------|
| 防抖 | 搜索输入、表单验证、按钮重复点击 | 延迟执行，重新计时 | 只有最后一次生效 |
| 节流 | 滚动事件、鼠标移动、窗口resize | 限制执行频率 | 保证执行频率 |

**知识链：** 事件处理 → 性能优化 → 用户体验 → 实际应用

---

## 异步编程模式

### Q11: Promise模式的实现原理是什么？如何手写一个简单的Promise？

**答案：**
Promise是异步编程的一种解决方案，代表了未来将要完成的异步操作的结果。

```javascript
// 简化版Promise实现
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.reason = undefined;
    this.onFulfilledCallbacks = [];
    this.onRejectedCallbacks = [];
    
    const resolve = (value) => {
      if (this.state === 'pending') {
        this.state = 'fulfilled';
        this.value = value;
        this.onFulfilledCallbacks.forEach(callback => callback(value));
      }
    };
    
    const reject = (reason) => {
      if (this.state === 'pending') {
        this.state = 'rejected';
        this.reason = reason;
        this.onRejectedCallbacks.forEach(callback => callback(reason));
      }
    };
    
    try {
      executor(resolve, reject);
    } catch (error) {
      reject(error);
    }
  }
  
  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const handleFulfilled = (value) => {
        try {
          if (typeof onFulfilled === 'function') {
            const result = onFulfilled(value);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } else {
            resolve(value);
          }
        } catch (error) {
          reject(error);
        }
      };
      
      const handleRejected = (reason) => {
        try {
          if (typeof onRejected === 'function') {
            const result = onRejected(reason);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } else {
            reject(reason);
          }
        } catch (error) {
          reject(error);
        }
      };
      
      if (this.state === 'fulfilled') {
        setTimeout(() => handleFulfilled(this.value), 0);
      } else if (this.state === 'rejected') {
        setTimeout(() => handleRejected(this.reason), 0);
      } else {
        this.onFulfilledCallbacks.push(handleFulfilled);
        this.onRejectedCallbacks.push(handleRejected);
      }
    });
  }
  
  catch(onRejected) {
    return this.then(null, onRejected);
  }
  
  finally(callback) {
    return this.then(
      value => MyPromise.resolve(callback()).then(() => value),
      reason => MyPromise.resolve(callback()).then(() => { throw reason; })
    );
  }
  
  static resolve(value) {
    if (value instanceof MyPromise) {
      return value;
    }
    return new MyPromise(resolve => resolve(value));
  }
  
  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason));
  }
  
  static all(promises) {
    return new MyPromise((resolve, reject) => {
      const results = [];
      let completedCount = 0;
      
      if (promises.length === 0) {
        resolve(results);
        return;
      }
      
      promises.forEach((promise, index) => {
        MyPromise.resolve(promise).then(
          value => {
            results[index] = value;
            completedCount++;
            if (completedCount === promises.length) {
              resolve(results);
            }
          },
          reason => reject(reason)
        );
      });
    });
  }
  
  static race(promises) {
    return new MyPromise((resolve, reject) => {
      promises.forEach(promise => {
        MyPromise.resolve(promise).then(resolve, reject);
      });
    });
  }
}

// 使用示例
const promise1 = new MyPromise((resolve, reject) => {
  setTimeout(() => resolve('成功'), 1000);
});

promise1
  .then(value => {
    console.log(value); // 成功
    return value + ' -> 链式调用';
  })
  .then(value => {
    console.log(value); // 成功 -> 链式调用
  })
  .catch(error => {
    console.error(error);
  });

// Promise在实际项目中的应用
class ApiClient {
  constructor(baseURL) {
    this.baseURL = baseURL;
  }
  
  async request(url, options = {}) {
    const fullURL = `${this.baseURL}${url}`;
    
    try {
      const response = await fetch(fullURL, {
        ...options,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers
        }
      });
      
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      
      return await response.json();
    } catch (error) {
      console.error('API请求失败:', error);
      throw error;
    }
  }
  
  // 并行请求
  async getAllData() {
    try {
      const [users, posts, comments] = await Promise.all([
        this.request('/users'),
        this.request('/posts'),
        this.request('/comments')
      ]);
      
      return { users, posts, comments };
    } catch (error) {
      console.error('批量请求失败:', error);
      throw error;
    }
  }
  
  // 超时控制
  async requestWithTimeout(url, timeout = 5000) {
    const timeoutPromise = new Promise((_, reject) => {
      setTimeout(() => reject(new Error('请求超时')), timeout);
    });
    
    return Promise.race([
      this.request(url),
      timeoutPromise
    ]);
  }
}
```

**核心特性：**
- 状态不可逆：pending → fulfilled/rejected
- 链式调用：then返回新Promise
- 错误传播：catch捕获链条中的错误
- 异步执行：微任务队列

**应用场景：**
- HTTP请求处理
- 异步数据加载
- 文件操作
- 定时器封装

**知识链：** 异步处理 → 状态管理 → 链式调用 → 微任务队列

---

## 综合应用题

### Q12: 设计一个可配置的HTTP请求库，需要支持拦截器、重试、缓存等功能？

**答案：**
这是一个综合性的设计题，需要运用多种设计模式。

```javascript
class HttpClient {
  constructor(config = {}) {
    this.baseURL = config.baseURL || '';
    this.timeout = config.timeout || 5000;
    this.retryCount = config.retryCount || 3;
    this.cache = new Map();
    this.requestInterceptors = [];
    this.responseInterceptors = [];
  }
  
  // 拦截器模式
  interceptors = {
    request: {
      use: (fulfilled, rejected) => {
        this.requestInterceptors.push({ fulfilled, rejected });
      }
    },
    response: {
      use: (fulfilled, rejected) => {
        this.responseInterceptors.push({ fulfilled, rejected });
      }
    }
  };
  
  // 请求方法
  async request(config) {
    // 应用请求拦截器
    let finalConfig = { ...config };
    for (const interceptor of this.requestInterceptors) {
      try {
        finalConfig = await interceptor.fulfilled(finalConfig);
      } catch (error) {
        if (interceptor.rejected) {
          return interceptor.rejected(error);
        }
        throw error;
      }
    }
    
    // 缓存检查
    const cacheKey = this.getCacheKey(finalConfig);
    if (finalConfig.cache && this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }
    
    // 执行请求（带重试机制）
    const response = await this.executeWithRetry(finalConfig);
    
    // 应用响应拦截器
    let finalResponse = response;
    for (const interceptor of this.responseInterceptors) {
      try {
        finalResponse = await interceptor.fulfilled(finalResponse);
      } catch (error) {
        if (interceptor.rejected) {
          return interceptor.rejected(error);
        }
        throw error;
      }
    }
    
    // 缓存响应
    if (finalConfig.cache) {
      this.cache.set(cacheKey, finalResponse);
      // 设置缓存过期
      setTimeout(() => {
        this.cache.delete(cacheKey);
      }, finalConfig.cacheTime || 60000);
    }
    
    return finalResponse;
  }
  
  // 重试机制
  async executeWithRetry(config, currentAttempt = 1) {
    try {
      return await this.executeRequest(config);
    } catch (error) {
      if (currentAttempt < this.retryCount && this.shouldRetry(error)) {
        console.log(`请求失败，进行第${currentAttempt}次重试`);
        await this.delay(Math.pow(2, currentAttempt) * 1000); // 指数退避
        return this.executeWithRetry(config, currentAttempt + 1);
      }
      throw error;
    }
  }
  
  // 实际请求执行
  async executeRequest(config) {
    const url = this.buildURL(config);
    const options = this.buildRequestOptions(config);
    
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), this.timeout);
    
    try {
      const response = await fetch(url, {
        ...options,
        signal: controller.signal
      });
      
      clearTimeout(timeoutId);
      
      if (!response.ok) {
        throw new HttpError(response.status, response.statusText, response);
      }
      
      const data = await response.json();
      return {
        data,
        status: response.status,
        headers: response.headers,
        config
      };
    } catch (error) {
      clearTimeout(timeoutId);
      throw error;
    }
  }
  
  // 工具方法
  buildURL(config) {
    let url = config.url;
    if (this.baseURL && !url.startsWith('http')) {
      url = `${this.baseURL}${url}`;
    }
    
    if (config.params) {
      const searchParams = new URLSearchParams(config.params);
      url += `?${searchParams.toString()}`;
    }
    
    return url;
  }
  
  buildRequestOptions(config) {
    return {
      method: config.method || 'GET',
      headers: {
        'Content-Type': 'application/json',
        ...config.headers
      },
      body: config.data ? JSON.stringify(config.data) : undefined
    };
  }
  
  getCacheKey(config) {
    return `${config.method || 'GET'}-${this.buildURL(config)}`;
  }
  
  shouldRetry(error) {
    return error.name === 'TypeError' || // 网络错误
           (error.status >= 500 && error.status < 600); // 服务器错误
  }
  
  delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
  
  // 便捷方法
  get(url, config = {}) {
    return this.request({ ...config, method: 'GET', url });
  }
  
  post(url, data, config = {}) {
    return this.request({ ...config, method: 'POST', url, data });
  }
  
  put(url, data, config = {}) {
    return this.request({ ...config, method: 'PUT', url, data });
  }
  
  delete(url, config = {}) {
    return this.request({ ...config, method: 'DELETE', url });
  }
}

// 自定义错误类
class HttpError extends Error {
  constructor(status, message, response) {
    super(message);
    this.name = 'HttpError';
    this.status = status;
    this.response = response;
  }
}

// 使用示例
const client = new HttpClient({
  baseURL: 'https://api.example.com',
  timeout: 10000,
  retryCount: 3
});

// 添加请求拦截器 - 添加认证token
client.interceptors.request.use(
  config => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  error => Promise.reject(error)
);

// 添加响应拦截器 - 统一错误处理
client.interceptors.response.use(
  response => response,
  error => {
    if (error.status === 401) {
      // 重定向到登录页
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

// 使用客户端
async function fetchUserData() {
  try {
    const response = await client.get('/users/1', {
      cache: true,
      cacheTime: 300000 // 5分钟缓存
    });
    
    console.log('用户数据:', response.data);
  } catch (error) {
    console.error('获取用户数据失败:', error);
  }
}
```

**设计模式应用：**
- **策略模式**：不同的请求方法（GET、POST等）
- **装饰器模式**：拦截器系统
- **代理模式**：缓存机制
- **模板方法模式**：请求处理流程
- **单例模式**：全局HTTP客户端实例

**知识链：** 需求分析 → 架构设计 → 模式选择 → 功能实现 → 扩展优化

---

## 复习建议

### 学习路径建议
1. **基础模式掌握**：先学习单例、工厂、观察者等常用模式
2. **JavaScript特色**：重点理解模块模式、函数式模式、异步模式
3. **框架应用**：结合React/Vue理解模式在框架中的应用
4. **项目实践**：在实际项目中应用和改进设计模式

### 面试准备技巧
1. **理解原理**：不只是记住实现，要理解为什么这样设计
2. **对比分析**：能够比较不同模式的优缺点和适用场景
3. **实际应用**：准备几个项目中使用设计模式的实例
4. **代码实现**：能够手写常用模式的实现代码

### 常见追问
- 这个模式解决了什么问题？
- 有哪些变体实现？
- 在什么情况下不建议使用？
- 如何与其他模式结合使用？

掌握这些设计模式将大大提升您的JavaScript编程水平和系统设计能力！
