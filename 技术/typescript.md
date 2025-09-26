我来详细为您介绍TypeScript的原理、知识点以及面试要点。

## 1. TypeScript原理与核心知识点

### TypeScript基本原理

TypeScript是JavaScript的超集，它在JavaScript基础上添加了静态类型检查。TypeScript代码需要编译成JavaScript才能运行。

**编译流程：**
```
TypeScript源码 → TypeScript编译器(tsc) → JavaScript代码 → 运行时执行
```

### 核心知识点详解

#### 1.1 基础类型系统

**基本类型：**
```typescript
// 基本类型
let name: string = "张三";
let age: number = 25;
let isStudent: boolean = true;
let nothing: null = null;
let notDefined: undefined = undefined;

// 数组类型
let numbers: number[] = [1, 2, 3];
let names: Array<string> = ["alice", "bob"];

// 元组类型
let person: [string, number] = ["张三", 25];

// 枚举类型
enum Color {
  Red,
  Green,
  Blue
}
let color: Color = Color.Red;

// any类型（尽量避免使用）
let anything: any = "可以是任何类型";

// void类型（通常用于函数返回值）
function sayHello(): void {
  console.log("Hello");
}

// never类型（永远不会有返回值）
function error(): never {
  throw new Error("错误");
}
```

#### 1.2 接口（Interface）

```typescript
// 基本接口
interface User {
  name: string;
  age: number;
  email?: string; // 可选属性
  readonly id: number; // 只读属性
}

// 函数接口
interface Calculate {
  (x: number, y: number): number;
}

const add: Calculate = (a, b) => a + b;

// 索引签名
interface Dictionary {
  [key: string]: any;
}

// 接口继承
interface Student extends User {
  studentId: string;
  grade: number;
}

// 混合类型接口
interface Counter {
  (start: number): string;
  interval: number;
  reset(): void;
}
```

#### 1.3 类（Class）

```typescript
// 基本类
class Animal {
  private name: string;
  protected age: number;
  public species: string;

  constructor(name: string, age: number, species: string) {
    this.name = name;
    this.age = age;
    this.species = species;
  }

  public makeSound(): void {
    console.log(`${this.name} makes a sound`);
  }

  protected getAge(): number {
    return this.age;
  }
}

// 继承
class Dog extends Animal {
  private breed: string;

  constructor(name: string, age: number, breed: string) {
    super(name, age, "犬科");
    this.breed = breed;
  }

  public bark(): void {
    console.log("汪汪！");
  }

  public getInfo(): string {
    return `年龄: ${this.getAge()}, 品种: ${this.breed}`;
  }
}

// 抽象类
abstract class Shape {
  abstract calculateArea(): number;
  
  public displayArea(): void {
    console.log(`面积: ${this.calculateArea()}`);
  }
}

class Circle extends Shape {
  constructor(private radius: number) {
    super();
  }

  calculateArea(): number {
    return Math.PI * this.radius ** 2;
  }
}
```

#### 1.4 泛型（Generics）

```typescript
// 基本泛型函数
function identity<T>(arg: T): T {
  return arg;
}

let result1 = identity<string>("hello");
let result2 = identity<number>(42);

// 泛型接口
interface GenericRepository<T> {
  save(entity: T): void;
  findById(id: number): T | null;
  findAll(): T[];
}

// 泛型类
class DataStore<T> {
  private data: T[] = [];

  add(item: T): void {
    this.data.push(item);
  }

  get(index: number): T | undefined {
    return this.data[index];
  }

  getAll(): T[] {
    return this.data;
  }
}

// 泛型约束
interface Lengthwise {
  length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}

// 条件类型
type NonNullable<T> = T extends null | undefined ? never : T;

// 映射类型
type Partial<T> = {
  [P in keyof T]?: T[P];
}

type Required<T> = {
  [P in keyof T]-?: T[P];
}
```

#### 1.5 高级类型

```typescript
// 联合类型
type StringOrNumber = string | number;

// 交叉类型
type Person = { name: string } & { age: number };

// 类型别名
type UserID = string | number;
type EventHandler = (event: Event) => void;

// 字面量类型
type Direction = "up" | "down" | "left" | "right";
type ButtonSize = "small" | "medium" | "large";

// 索引类型
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// 工具类型
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

type PartialUser = Partial<User>; // 所有属性可选
type RequiredUser = Required<User>; // 所有属性必需
type UserEmail = Pick<User, 'email'>; // 选择特定属性
type UserWithoutId = Omit<User, 'id'>; // 排除特定属性
type UserRecord = Record<string, User>; // 记录类型
```

#### 1.6 模块系统

```typescript
// 导出
export interface User {
  name: string;
  age: number;
}

export class UserService {
  getUsers(): User[] {
    return [];
  }
}

export const API_URL = "https://api.example.com";

// 默认导出
export default class Logger {
  log(message: string): void {
    console.log(message);
  }
}

// 导入
import Logger, { User, UserService, API_URL } from './user-module';
import * as UserModule from './user-module';

// 命名空间
namespace Geometry {
  export interface Point {
    x: number;
    y: number;
  }
  
  export function distance(p1: Point, p2: Point): number {
    return Math.sqrt((p1.x - p2.x) ** 2 + (p1.y - p2.y) ** 2);
  }
}
```

## 2. TypeScript面试重点

### 2.1 类型系统相关

**问题1：什么是结构化类型系统（鸭子类型）？**

```typescript
// TypeScript使用结构化类型系统
interface Duck {
  swim(): void;
  quack(): void;
}

class RealDuck {
  swim() { console.log("游泳"); }
  quack() { console.log("嘎嘎"); }
}

class RobotDuck {
  swim() { console.log("机械游泳"); }
  quack() { console.log("电子嘎嘎"); }
  charge() { console.log("充电"); } // 额外方法
}

// 都能赋值给Duck类型，因为结构匹配
let duck1: Duck = new RealDuck();
let duck2: Duck = new RobotDuck();
```

**问题2：any、unknown、never的区别？**

```typescript
// any：任意类型，关闭类型检查
let value1: any = 42;
value1.foo.bar; // 不报错，但运行时可能出错

// unknown：类型安全的any
let value2: unknown = 42;
// value2.foo.bar; // 编译错误
if (typeof value2 === 'string') {
  value2.toUpperCase(); // 类型守卫后可以使用
}

// never：永不存在的值
function errorFunc(): never {
  throw new Error();
}

function infiniteLoop(): never {
  while(true) {}
}

// never在联合类型中会被忽略
type Example = string | number | never; // 等同于 string | number
```

**问题3：类型断言vs类型守卫？**

```typescript
// 类型断言（需要开发者确保正确性）
let someValue: unknown = "hello world";
let strLength1: number = (someValue as string).length;
let strLength2: number = (<string>someValue).length;

// 类型守卫（运行时检查）
function isString(x: unknown): x is string {
  return typeof x === "string";
}

function processValue(value: unknown) {
  if (isString(value)) {
    // 在这个块中，TypeScript知道value是string类型
    console.log(value.toUpperCase());
  }
}

// 内置类型守卫
function example(x: string | number) {
  if (typeof x === "string") {
    // x是string
    console.log(x.charAt(0));
  } else {
    // x是number
    console.log(x.toFixed(2));
  }
}
```

### 2.2 泛型与高级类型

**问题4：实现一个深度Readonly类型？**

```typescript
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object 
    ? DeepReadonly<T[P]> 
    : T[P];
};

interface User {
  name: string;
  address: {
    street: string;
    city: string;
  };
  hobbies: string[];
}

type ReadonlyUser = DeepReadonly<User>;
// 结果：所有嵌套属性都是只读的
```

**问题5：什么是协变和逆变？**

```typescript
// 协变（Covariance）- 子类型关系保持一致
interface Animal { name: string; }
interface Dog extends Animal { breed: string; }

// 数组是协变的
let animals: Animal[] = [];
let dogs: Dog[] = [];
animals = dogs; // ✅ 正确：Dog[]可以赋值给Animal[]

// 逆变（Contravariance）- 子类型关系相反
type EventHandler<T> = (event: T) => void;

let animalHandler: EventHandler<Animal> = (animal) => console.log(animal.name);
let dogHandler: EventHandler<Dog> = (dog) => console.log(dog.breed);

// 函数参数是逆变的
dogHandler = animalHandler; // ✅ 正确
// animalHandler = dogHandler; // ❌ 错误
```

**问题6：条件类型的应用？**

```typescript
// 条件类型
type NonNullable<T> = T extends null | undefined ? never : T;

// 提取函数返回类型
type ReturnType<T extends (...args: any) => any> = 
  T extends (...args: any) => infer R ? R : any;

// 提取数组元素类型
type ElementType<T> = T extends (infer U)[] ? U : never;

type StringArray = string[];
type Element = ElementType<StringArray>; // string

// 分布式条件类型
type ToArray<T> = T extends any ? T[] : never;
type Example = ToArray<string | number>; // string[] | number[]
```

### 2.3 实用工具类型

**问题7：手写Pick和Omit？**

```typescript
// 手写Pick
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

// 手写Omit
type MyOmit<T, K extends keyof T> = {
  [P in keyof T as P extends K ? never : P]: T[P];
};

// 使用示例
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type PublicUser = MyPick<User, 'id' | 'name' | 'email'>;
type CreateUser = MyOmit<User, 'id'>;
```

**问题8：如何实现函数重载？**

```typescript
// 函数重载声明
function createDate(timestamp: number): Date;
function createDate(year: number, month: number, day: number): Date;
function createDate(dateString: string): Date;

// 函数实现
function createDate(
  timestampOrYearOrDateString: number | string,
  month?: number,
  day?: number
): Date {
  if (typeof timestampOrYearOrDateString === 'number') {
    if (month !== undefined && day !== undefined) {
      // 年月日形式
      return new Date(timestampOrYearOrDateString, month - 1, day);
    } else {
      // 时间戳形式
      return new Date(timestampOrYearOrDateString);
    }
  } else {
    // 字符串形式
    return new Date(timestampOrYearOrDateString);
  }
}

// 使用
const date1 = createDate(1640995200000);
const date2 = createDate(2022, 1, 1);
const date3 = createDate("2022-01-01");
```

### 2.4 装饰器

**问题9：装饰器的实现原理？**

```typescript
// 类装饰器
function Entity(tableName: string) {
  return function<T extends { new (...args: any[]): {} }>(constructor: T) {
    return class extends constructor {
      tableName = tableName;
    };
  };
}

// 方法装饰器
function LogExecutionTime(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  const originalMethod = descriptor.value;
  
  descriptor.value = function(...args: any[]) {
    const start = performance.now();
    const result = originalMethod.apply(this, args);
    const end = performance.now();
    console.log(`${propertyKey} 执行时间: ${end - start}ms`);
    return result;
  };
}

// 属性装饰器
function MinLength(length: number) {
  return function(target: any, propertyKey: string) {
    let value = target[propertyKey];
    
    const getter = () => value;
    const setter = (newValue: string) => {
      if (newValue.length < length) {
        throw new Error(`${propertyKey} 最小长度为 ${length}`);
      }
      value = newValue;
    };
    
    Object.defineProperty(target, propertyKey, {
      get: getter,
      set: setter,
      enumerable: true,
      configurable: true
    });
  };
}

// 使用装饰器
@Entity("users")
class User {
  @MinLength(3)
  name: string;
  
  constructor(name: string) {
    this.name = name;
  }
  
  @LogExecutionTime
  async fetchData() {
    // 模拟异步操作
    await new Promise(resolve => setTimeout(resolve, 100));
    return "数据获取完成";
  }
}
```

### 2.5 实际项目应用

**问题10：在React项目中如何使用TypeScript？**

```typescript
import React, { useState, useEffect, ReactNode } from 'react';

// Props类型定义
interface UserCardProps {
  user: {
    id: number;
    name: string;
    email: string;
    avatar?: string;
  };
  onEdit?: (userId: number) => void;
  className?: string;
  children?: ReactNode;
}

// 函数组件
const UserCard: React.FC<UserCardProps> = ({ 
  user, 
  onEdit, 
  className = '', 
  children 
}) => {
  const [isLoading, setIsLoading] = useState<boolean>(false);
  
  const handleEdit = () => {
    if (onEdit) {
      setIsLoading(true);
      onEdit(user.id);
    }
  };
  
  useEffect(() => {
    // 副作用处理
    return () => {
      // 清理函数
    };
  }, [user.id]);
  
  return (
    <div className={`user-card ${className}`}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {onEdit && (
        <button onClick={handleEdit} disabled={isLoading}>
          {isLoading ? '保存中...' : '编辑'}
        </button>
      )}
      {children}
    </div>
  );
};

// 自定义Hook
function useLocalStorage<T>(
  key: string, 
  initialValue: T
): [T, (value: T) => void] {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(`Error reading localStorage key "${key}":`, error);
      return initialValue;
    }
  });
  
  const setValue = (value: T) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error);
    }
  };
  
  return [storedValue, setValue];
}
```

### 2.6 配置与工具链

**问题11：tsconfig.json的重要配置项？**

```json
{
  "compilerOptions": {
    "target": "ES2020",                    // 编译目标
    "lib": ["ES2020", "DOM"],             // 包含的库文件
    "module": "CommonJS",                  // 模块系统
    "moduleResolution": "node",            // 模块解析策略
    "esModuleInterop": true,              // ES模块互操作
    "allowSyntheticDefaultImports": true,  // 允许合成默认导入
    "resolveJsonModule": true,             // 解析JSON模块
    "jsx": "react-jsx",                    // JSX编译方式
    
    // 类型检查
    "strict": true,                        // 启用严格模式
    "noImplicitAny": true,                // 不允许隐式any
    "strictNullChecks": true,             // 严格空值检查
    "strictFunctionTypes": true,          // 严格函数类型检查
    "noImplicitReturns": true,           // 函数必须有返回值
    "noUnusedLocals": true,              // 不允许未使用的局部变量
    "noUnusedParameters": true,          // 不允许未使用的参数
    
    // 输出
    "outDir": "./dist",                   // 输出目录
    "rootDir": "./src",                   // 根目录
    "removeComments": true,               // 移除注释
    "sourceMap": true,                    // 生成source map
    "declaration": true,                  // 生成声明文件
    "declarationMap": true,               // 生成声明映射文件
    
    // 路径映射
    "baseUrl": "./",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@utils/*": ["src/utils/*"]
    }
  },
  "include": [
    "src/**/*",
    "types/**/*"
  ],
  "exclude": [
    "node_modules",
    "dist",
    "**/*.spec.ts",
    "**/*.test.ts"
  ]
}
```

这些知识点和面试题涵盖了TypeScript的核心概念和实际应用场景。掌握这些内容可以帮助您在面试中表现出色，也能在实际项目中更好地使用TypeScript。