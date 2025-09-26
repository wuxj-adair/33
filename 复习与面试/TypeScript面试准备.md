# TypeScript面试准备 - 知识点与常考问答

## 📋 目录

1. [TypeScript基础概念](#1-typescript基础概念)
2. [基础类型系统](#2-基础类型系统)
3. [高级类型](#3-高级类型)
4. [接口和类](#4-接口和类)
5. [泛型编程](#5-泛型编程)
6. [模块系统](#6-模块系统)
7. [编译配置](#7-编译配置)
8. [实战应用](#8-实战应用)
9. [性能优化](#9-性能优化)
10. [工具链集成](#10-工具链集成)

---

## 1. TypeScript基础概念

### Q1: TypeScript是什么？它与JavaScript的关系是什么？
**回答要点：**
- TypeScript是Microsoft开发的JavaScript的超集，添加了静态类型定义
- **主要特性：**
  1. **静态类型检查**：编译时发现类型错误
  2. **现代JavaScript特性**：支持ES6+语法
  3. **向下兼容**：可以编译为任意版本的JavaScript
  4. **渐进式采用**：可以逐步添加类型定义
  5. **强大的工具支持**：IDE智能提示、重构等

**关系说明：**
```typescript
// JavaScript代码
function greet(name) {
  return "Hello " + name;
}

// TypeScript代码
function greet(name: string): string {
  return "Hello " + name;
}
```

### Q2: TypeScript的编译过程是怎样的？
**回答要点：**
- TypeScript编译器(tsc)将.ts文件编译为.js文件
- **编译步骤：**
  1. **词法分析**：将源码分解为token
  2. **语法分析**：构建抽象语法树(AST)
  3. **语义分析**：类型检查、作用域分析
  4. **代码生成**：生成JavaScript代码
  5. **声明文件生成**：生成.d.ts文件

```json
// tsconfig.json配置示例
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Q3: any、unknown、never的区别是什么？
**回答要点：**

**any类型：**
```typescript
let value: any = 42;
value = "hello";        // ✅ 允许
value.foo.bar.baz;     // ✅ 允许任何操作
value();               // ✅ 允许调用
```

**unknown类型：**
```typescript
let value: unknown = 42;
value = "hello";       // ✅ 允许赋值

// ❌ 以下操作需要类型检查
// value.toUpperCase();   

// ✅ 正确使用方式
if (typeof value === "string") {
  value.toUpperCase();  // 类型收窄后可以使用
}
```

**never类型：**
```typescript
// 函数永不返回
function throwError(message: string): never {
  throw new Error(message);
}

// 无限循环
function infiniteLoop(): never {
  while (true) {}
}

// 用于穷尽检查
type Shape = Circle | Square;
function handleShape(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      // 处理圆形
      break;
    case "square":
      // 处理正方形
      break;
    default:
      const exhaustiveCheck: never = shape; // 确保处理所有情况
  }
}
```

---

## 2. 基础类型系统

### Q4: TypeScript中的基础类型有哪些？如何使用？
**回答要点：**

**原始类型：**
```typescript
// 基础类型
let isDone: boolean = false;
let age: number = 25;
let name: string = "张三";
let u: undefined = undefined;
let n: null = null;
let sym: symbol = Symbol("key");
let big: bigint = 100n;

// 数组类型
let list1: number[] = [1, 2, 3];
let list2: Array<number> = [1, 2, 3];

// 元组类型
let tuple: [string, number] = ["hello", 10];
```

**对象类型：**
```typescript
// 对象类型
let obj: { name: string; age: number } = {
  name: "张三",
  age: 25
};

// 函数类型
let myAdd: (x: number, y: number) => number = 
  function(x: number, y: number): number {
    return x + y;
  };
```

### Q5: 类型断言是什么？何时使用？有什么注意事项？
**回答要点：**

**类型断言语法：**
```typescript
// as语法（推荐）
let someValue: unknown = "this is a string";
let strLength: number = (someValue as string).length;

// 尖括号语法（JSX中不可用）
let strLength2: number = (<string>someValue).length;

// 非空断言操作符
let myName: string | undefined = getName();
let nameLength: number = myName!.length; // 告诉编译器myName不为空
```

**实际应用场景：**
```typescript
// DOM操作
const button = document.getElementById("myButton") as HTMLButtonElement;
button.addEventListener("click", () => {
  console.log("Button clicked");
});

// API响应类型断言
interface User {
  id: number;
  name: string;
}

fetch('/api/user')
  .then(response => response.json())
  .then(data => {
    const user = data as User;
    console.log(user.name);
  });

// 双重断言（谨慎使用）
const a = (expr as unknown) as T;
```

**注意事项：**
- 类型断言不是类型转换，不会改变运行时的值
- 断言可能导致运行时错误，需要确保断言的正确性
- 优先使用类型守卫而不是断言

### Q6: 联合类型和交叉类型的区别？如何使用？
**回答要点：**

**联合类型(Union Types)：**
```typescript
// 基础联合类型
type StringOrNumber = string | number;
let value: StringOrNumber = "hello";
value = 42; // ✅ 都可以

// 函数参数联合类型
function padLeft(value: string, padding: string | number) {
  if (typeof padding === "number") {
    return Array(padding + 1).join(" ") + value;
  }
  if (typeof padding === "string") {
    return padding + value;
  }
  throw new Error(`Expected string or number, got '${padding}'.`);
}
```

**交叉类型(Intersection Types)：**
```typescript
// 基础交叉类型
interface Colorful {
  color: string;
}

interface Circle {
  radius: number;
}

type ColorfulCircle = Colorful & Circle;

let cc: ColorfulCircle = {
  color: "red",
  radius: 42
};

// 函数交叉类型
interface Counter {
  (start: number): string;
  interval: number;
  reset(): void;
}

function getCounter(): Counter {
  let counter = (function (start: number) { }) as Counter;
  counter.interval = 123;
  counter.reset = function () { };
  return counter;
}
```

**实际应用对比：**
```typescript
// 联合类型 - "或"的关系
type Status = "loading" | "success" | "error";

// 交叉类型 - "与"的关系  
type Employee = Person & {
  employeeId: number;
  department: string;
};
```

---

## 3. 高级类型

### Q7: 什么是类型守卫？有哪些实现方式？
**回答要点：**

**typeof类型守卫：**
```typescript
function padLeft(value: string, padding: string | number) {
  if (typeof padding === "number") {
    // 在这个分支中，TypeScript知道padding是number类型
    return Array(padding + 1).join(" ") + value;
  }
  if (typeof padding === "string") {
    // 在这个分支中，TypeScript知道padding是string类型
    return padding + value;
  }
}
```

**instanceof类型守卫：**
```typescript
class Bird {
  fly() {
    console.log("bird fly");
  }
  layEggs() {
    console.log("bird lay eggs");
  }
}

class Fish {
  swim() {
    console.log("fish swim");
  }
  layEggs() {
    console.log("fish lay eggs");
  }
}

function getRandomAnimal(): Bird | Fish {
  return Math.random() > 0.5 ? new Bird() : new Fish();
}

let animal = getRandomAnimal();

if (animal instanceof Bird) {
  animal.fly(); // TypeScript知道这是Bird
}
if (animal instanceof Fish) {
  animal.swim(); // TypeScript知道这是Fish
}
```

**自定义类型守卫：**
```typescript
interface Fish {
  swim: () => void;
}

interface Bird {
  fly: () => void;
}

// 自定义类型守卫函数
function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

function move(pet: Fish | Bird) {
  if (isFish(pet)) {
    pet.swim(); // TypeScript知道pet是Fish
  } else {
    pet.fly();  // TypeScript知道pet是Bird
  }
}
```

**in操作符类型守卫：**
```typescript
function move(pet: Fish | Bird) {
  if ("swim" in pet) {
    pet.swim(); // TypeScript知道pet是Fish
  } else {
    pet.fly();  // TypeScript知道pet是Bird
  }
}
```

### Q8: 条件类型是什么？如何使用？
**回答要点：**

**基础条件类型：**
```typescript
// 条件类型语法：T extends U ? X : Y
type TypeName<T> = 
  T extends string ? "string" :
  T extends number ? "number" :
  T extends boolean ? "boolean" :
  T extends undefined ? "undefined" :
  T extends Function ? "function" :
  "object";

type T0 = TypeName<string>;    // "string"
type T1 = TypeName<"a">;       // "string"
type T2 = TypeName<true>;      // "boolean"
type T3 = TypeName<() => void>; // "function"
```

**分布式条件类型：**
```typescript
// 当T是联合类型时，条件类型会分布到每个成员上
type ToArray<Type> = Type extends any ? Type[] : never;

type StrArrOrNumArr = ToArray<string | number>;
// 等价于 string[] | number[]

// 实际应用：排除某些类型
type Diff<T, U> = T extends U ? never : T;
type Filter<T, U> = T extends U ? T : never;

type T1 = Diff<"a" | "b" | "c" | "d", "a" | "c" | "f">; 
// "b" | "d"

type T2 = Filter<string | number | (() => void), Function>; 
// () => void
```

**infer关键字推断类型：**
```typescript
// 推断函数返回类型
type ReturnType<T extends (...args: any) => any> = 
  T extends (...args: any) => infer R ? R : any;

type T0 = ReturnType<() => string>;  // string
type T1 = ReturnType<(s: string) => void>;  // void

// 推断数组元素类型
type Flatten<T> = T extends (infer U)[] ? U : T;

type T2 = Flatten<string[]>;  // string
type T3 = Flatten<number>;    // number

// 推断Promise resolve类型
type Unpacked<T> =
  T extends Promise<infer U> ? U :
  T extends (...args: any[]) => infer U ? U :
  T extends (infer U)[] ? U :
  T;

type T4 = Unpacked<Promise<string>>;  // string
type T5 = Unpacked<string[]>;         // string
type T6 = Unpacked<() => number>;     // number
```

### Q9: 映射类型是什么？内置工具类型有哪些？
**回答要点：**

**基础映射类型：**
```typescript
// 基础映射类型语法
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

type Partial<T> = {
  [P in keyof T]?: T[P];
};

interface Person {
  name: string;
  age: number;
}

type ReadonlyPerson = Readonly<Person>;
// { readonly name: string; readonly age: number; }

type PartialPerson = Partial<Person>;
// { name?: string; age?: number; }
```

**常用内置工具类型：**
```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

// Partial<T> - 所有属性变为可选
type PartialUser = Partial<User>;

// Required<T> - 所有属性变为必需
type RequiredUser = Required<PartialUser>;

// Readonly<T> - 所有属性变为只读
type ReadonlyUser = Readonly<User>;

// Pick<T, K> - 选择指定属性
type UserSummary = Pick<User, "id" | "name">;
// { id: number; name: string; }

// Omit<T, K> - 排除指定属性
type UserWithoutEmail = Omit<User, "email">;
// { id: number; name: string; age: number; }

// Record<K, T> - 创建键值对类型
type UserRoles = Record<string, User>;
// { [key: string]: User; }

// Exclude<T, U> - 从T中排除可以赋值给U的类型
type T0 = Exclude<"a" | "b" | "c", "a">;  // "b" | "c"

// Extract<T, U> - 提取T中可以赋值给U的类型
type T1 = Extract<"a" | "b" | "c", "a" | "f">;  // "a"

// NonNullable<T> - 排除null和undefined
type T2 = NonNullable<string | number | undefined>;  // string | number
```

**高级映射类型：**
```typescript
// 键重映射
type Getters<Type> = {
  [Property in keyof Type as `get${Capitalize<string & Property>}`]: () => Type[Property]
};

interface Person {
  name: string;
  age: number;
  location: string;
}

type LazyPerson = Getters<Person>;
// {
//   getName: () => string;
//   getAge: () => number;
//   getLocation: () => string;
// }

// 过滤属性
type PickByType<T, U> = {
  [P in keyof T as T[P] extends U ? P : never]: T[P];
};

type StringProperties = PickByType<Person, string>;
// { name: string; location: string; }
```

---

## 4. 接口和类

### Q10: interface和type的区别是什么？什么时候使用哪个？
**回答要点：**

**语法和使用对比：**
```typescript
// interface定义
interface User {
  id: number;
  name: string;
}

// type定义  
type User2 = {
  id: number;
  name: string;
};
```

**主要区别：**

| 特性 | interface | type |
|------|-----------|------|
| 扩展方式 | extends | & |
| 声明合并 | ✅ 支持 | ❌ 不支持 |
| 计算属性 | ❌ 不支持 | ✅ 支持 |
| 联合类型 | ❌ 不支持 | ✅ 支持 |
| 元组 | ❌ 不支持 | ✅ 支持 |

**接口扩展：**
```typescript
interface Animal {
  name: string;
}

interface Dog extends Animal {
  breed: string;
}

// 等价的type写法
type Animal2 = {
  name: string;
};

type Dog2 = Animal2 & {
  breed: string;
};
```

**声明合并：**
```typescript
// interface支持声明合并
interface Window {
  title: string;
}

interface Window {
  ts: string;
}

// 合并后的Window
// interface Window {
//   title: string;
//   ts: string;
// }

// type不支持声明合并
// type Window = { title: string; }
// type Window = { ts: string; }  // ❌ 错误：重复标识符
```

**type的独有特性：**
```typescript
// 联合类型
type StringOrNumber = string | number;

// 计算属性名
type Keys = "option1" | "option2";
type Flags = { [K in Keys]: boolean };

// 条件类型
type ApiResponse<T> = T extends string ? { message: T } : { data: T };

// 元组
type Point = [number, number];
```

**使用建议：**
- **使用interface**：定义对象结构、需要扩展、第三方库类型定义
- **使用type**：联合类型、计算类型、条件类型、元组

### Q11: TypeScript中的类是如何实现的？访问修饰符有什么作用？
**回答要点：**

**基础类定义：**
```typescript
class Animal {
  private _name: string;
  protected age: number;
  public species: string;
  readonly id: number;

  constructor(name: string, age: number, species: string) {
    this._name = name;
    this.age = age;
    this.species = species;
    this.id = Math.random();
  }

  public getName(): string {
    return this._name;
  }

  protected getAge(): number {
    return this.age;
  }

  private log(message: string): void {
    console.log(`${this._name}: ${message}`);
  }
}
```

**访问修饰符详解：**

| 修饰符 | 类内部 | 子类 | 实例 | 说明 |
|--------|-------|------|------|------|
| public | ✅ | ✅ | ✅ | 默认，公开访问 |
| protected | ✅ | ✅ | ❌ | 受保护，子类可访问 |
| private | ✅ | ❌ | ❌ | 私有，仅类内部访问 |
| readonly | ✅ | ✅ | ✅ | 只读，初始化后不可修改 |

**继承和多态：**
```typescript
class Dog extends Animal {
  private _breed: string;

  constructor(name: string, age: number, breed: string) {
    super(name, age, "Dog");
    this._breed = breed;
  }

  // 可以访问protected成员
  public getInfo(): string {
    return `${this.getName()} is ${this.getAge()} years old`;
  }

  // 方法重写
  public getName(): string {
    return `Dog: ${super.getName()}`;
  }

  // 无法访问private成员
  // private test() {
  //   console.log(this._name); // ❌ 错误：私有成员
  // }
}
```

**抽象类：**
```typescript
abstract class Shape {
  protected name: string;

  constructor(name: string) {
    this.name = name;
  }

  // 抽象方法，子类必须实现
  abstract getArea(): number;
  abstract getPerimeter(): number;

  // 具体方法，子类可以使用
  public displayInfo(): void {
    console.log(`Shape: ${this.name}, Area: ${this.getArea()}`);
  }
}

class Circle extends Shape {
  private radius: number;

  constructor(radius: number) {
    super("Circle");
    this.radius = radius;
  }

  getArea(): number {
    return Math.PI * this.radius ** 2;
  }

  getPerimeter(): number {
    return 2 * Math.PI * this.radius;
  }
}
```

---

## 5. 泛型编程

### Q12: 泛型是什么？如何使用？有什么好处？
**回答要点：**

**泛型基础概念：**
- 泛型允许我们在定义函数、接口或类时不预先指定具体类型
- 在使用时再指定类型，提供类型安全和代码复用

**泛型函数：**
```typescript
// 基础泛型函数
function identity<T>(arg: T): T {
  return arg;
}

// 使用
let output1 = identity<string>("myString");  // 显式指定类型
let output2 = identity("myString");          // 类型推断

// 泛型数组操作
function getArrayLength<T>(arr: T[]): number {
  return arr.length;
}

function getFirst<T>(arr: T[]): T | undefined {
  return arr[0];
}

const numbers = [1, 2, 3];
const firstNumber = getFirst(numbers); // number | undefined
const strings = ["a", "b", "c"];
const firstString = getFirst(strings); // string | undefined
```

**泛型接口：**
```typescript
interface GenericIdentityFn<T> {
  (arg: T): T;
}

interface KeyValuePair<K, V> {
  key: K;
  value: V;
}

interface Repository<T> {
  create(item: T): T;
  findById(id: number): T | null;
  findAll(): T[];
  update(id: number, item: Partial<T>): T;
  delete(id: number): boolean;
}

// 使用
class UserRepository implements Repository<User> {
  create(user: User): User {
    // 实现创建用户逻辑
    return user;
  }
  
  findById(id: number): User | null {
    // 实现查找用户逻辑
    return null;
  }
  
  // ... 其他方法实现
}
```

**泛型类：**
```typescript
class GenericNumber<T> {
  zeroValue: T;
  add: (x: T, y: T) => T;

  constructor(zeroValue: T, addFn: (x: T, y: T) => T) {
    this.zeroValue = zeroValue;
    this.add = addFn;
  }
}

let myGenericNumber = new GenericNumber<number>(0, (x, y) => x + y);
let myGenericString = new GenericNumber<string>("", (x, y) => x + y);
```

### Q13: 泛型约束是什么？如何使用？
**回答要点：**

**extends约束：**
```typescript
// 基础约束
interface Lengthwise {
  length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);  // 现在我们知道arg有length属性
  return arg;
}

// 使用
loggingIdentity("hello");     // ✅ string有length属性
loggingIdentity([1, 2, 3]);   // ✅ array有length属性
loggingIdentity({ length: 10, value: 3 }); // ✅ 对象有length属性
// loggingIdentity(3);        // ❌ number没有length属性
```

**keyof约束：**
```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

let person = { name: "Alice", age: 30, email: "alice@example.com" };

let name = getProperty(person, "name");     // string
let age = getProperty(person, "age");       // number
// let invalid = getProperty(person, "height"); // ❌ 错误：属性不存在
```

**条件约束：**
```typescript
// 只允许数组类型
type ArrayElement<T> = T extends (infer U)[] ? U : never;

type StringArray = ArrayElement<string[]>;  // string
type NumberArray = ArrayElement<number[]>;  // number
type NotArray = ArrayElement<string>;       // never

// 函数类型约束
type Parameters<T extends (...args: any) => any> = 
  T extends (...args: infer P) => any ? P : never;

type ReturnType<T extends (...args: any) => any> = 
  T extends (...args: any) => infer R ? R : any;

function example(a: string, b: number): boolean {
  return true;
}

type ExampleParams = Parameters<typeof example>; // [string, number]
type ExampleReturn = ReturnType<typeof example>; // boolean
```

**多重约束：**
```typescript
interface Serializable {
  serialize(): string;
}

interface Timestamped {
  timestamp: Date;
}

function processData<T extends Serializable & Timestamped>(data: T): string {
  return `${data.timestamp.toISOString()}: ${data.serialize()}`;
}

class MyData implements Serializable, Timestamped {
  timestamp = new Date();
  value: string;

  constructor(value: string) {
    this.value = value;
  }

  serialize(): string {
    return JSON.stringify({ value: this.value });
  }
}

const result = processData(new MyData("test"));
```

### Q14: 常用的内置工具类型有哪些？如何实现？
**回答要点：**

**基础工具类型实现：**
```typescript
// Partial<T> - 将所有属性变为可选
type MyPartial<T> = {
  [P in keyof T]?: T[P];
};

// Required<T> - 将所有属性变为必需
type MyRequired<T> = {
  [P in keyof T]-?: T[P];
};

// Readonly<T> - 将所有属性变为只读
type MyReadonly<T> = {
  readonly [P in keyof T]: T[P];
};

// Pick<T, K> - 选择指定属性
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

// Omit<T, K> - 排除指定属性
type MyOmit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;

// Record<K, T> - 创建键值对类型
type MyRecord<K extends keyof any, T> = {
  [P in K]: T;
};
```

**函数相关工具类型：**
```typescript
// Parameters<T> - 获取函数参数类型
type MyParameters<T extends (...args: any) => any> = 
  T extends (...args: infer P) => any ? P : never;

// ReturnType<T> - 获取函数返回类型
type MyReturnType<T extends (...args: any) => any> = 
  T extends (...args: any) => infer R ? R : any;

// ConstructorParameters<T> - 获取构造函数参数类型
type MyConstructorParameters<T extends new (...args: any) => any> = 
  T extends new (...args: infer P) => any ? P : never;

// InstanceType<T> - 获取构造函数实例类型
type MyInstanceType<T extends new (...args: any) => any> = 
  T extends new (...args: any) => infer R ? R : any;
```

**实际应用示例：**
```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// API响应类型（排除敏感信息）
type UserResponse = Omit<User, 'password'>;

// 创建用户请求类型（排除自动生成的字段）
type CreateUserRequest = Omit<User, 'id' | 'createdAt'>;

// 更新用户请求类型（所有字段可选，排除不可更新的字段）
type UpdateUserRequest = Partial<Omit<User, 'id' | 'createdAt'>>;

// 用户查询条件类型
type UserQuery = Partial<Pick<User, 'name' | 'email'>>;

// 使用示例
async function createUser(userData: CreateUserRequest): Promise<UserResponse> {
  // 实现创建用户逻辑
  const user: User = {
    id: Date.now(),
    createdAt: new Date(),
    ...userData
  };
  
  // 返回时排除密码
  const { password, ...response } = user;
  return response;
}

async function updateUser(id: number, userData: UpdateUserRequest): Promise<UserResponse> {
  // 实现更新用户逻辑
  return {} as UserResponse;
}
```

---

## 6. 模块系统

### Q15: TypeScript如何处理模块？声明文件(.d.ts)的作用是什么？
**回答要点：**

**模块导入导出：**
```typescript
// math.ts - 导出模块
export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}

// 默认导出
export default class Calculator {
  add = add;
  subtract = subtract;
}

// 类型导出
export interface MathOperation {
  (a: number, b: number): number;
}

export type OperationType = 'add' | 'subtract' | 'multiply' | 'divide';
```

```typescript
// app.ts - 导入模块
import Calculator, { add, subtract, MathOperation, OperationType } from './math';

// 类型导入（仅用于类型检查，编译后会被删除）
import type { User } from './types';

// 命名空间导入
import * as MathUtils from './math';

const calc = new Calculator();
const result = add(1, 2);
const operation: MathOperation = subtract;
```

**声明文件(.d.ts)的作用：**

1. **为JavaScript库提供类型信息**
2. **定义全局变量、函数、类的类型**
3. **模块声明和类型声明**

```typescript
// types/jquery.d.ts - 为jQuery提供类型声明
declare var $: {
  (selector: string): {
    addClass(className: string): void;
    removeClass(className: string): void;
    html(content: string): void;
    html(): string;
  };
};

// 或者更完整的声明
declare namespace JQuery {
  interface JQueryStatic {
    (selector: string): JQuery;
  }
}

declare var $: JQuery.JQueryStatic;
```

**模块声明：**
```typescript
// types/custom-modules.d.ts
declare module "*.css" {
  const content: { [className: string]: string };
  export default content;
}

declare module "*.png" {
  const value: string;
  export default value;
}

declare module "lodash" {
  export function debounce<T extends (...args: any[]) => any>(
    func: T,
    wait?: number,
    options?: any
  ): T;
}

// 全局类型声明
declare global {
  interface Window {
    myGlobalFunction: () => void;
  }
  
  var ENV: 'development' | 'production';
}

// 模块增强
declare module "express" {
  interface Request {
    user?: {
      id: number;
      name: string;
    };
  }
}
```

### Q16: 如何在TypeScript项目中集成第三方JavaScript库？
**回答要点：**

**方法一：使用@types包**
```bash
# 安装类型定义
npm install --save-dev @types/lodash
npm install --save-dev @types/express
npm install --save-dev @types/react
```

```typescript
// 直接使用，TypeScript会自动找到类型定义
import _ from 'lodash';
import express from 'express';

const app = express();
const debouncedFunction = _.debounce(() => {
  console.log('执行');
}, 300);
```

**方法二：自定义声明文件**
```typescript
// types/my-library.d.ts
declare module 'my-custom-library' {
  interface Config {
    apiUrl: string;
    timeout: number;
  }

  interface MyLibrary {
    init(config: Config): void;
    request<T>(url: string): Promise<T>;
  }

  const library: MyLibrary;
  export default library;
}
```

**方法三：逐步类型化**
```typescript
// 对于没有类型定义的库，可以先用any
declare module 'some-untyped-library' {
  const library: any;
  export default library;
}

// 然后逐步添加具体类型
declare module 'some-untyped-library' {
  interface LibraryConfig {
    baseUrl: string;
    apiKey: string;
  }

  interface LibraryInstance {
    get(path: string): Promise<any>;
    post(path: string, data: any): Promise<any>;
  }

  function createInstance(config: LibraryConfig): LibraryInstance;
  export default createInstance;
}
```

**处理全局库：**
```typescript
// types/global-libs.d.ts
// 为传统的全局库声明类型
declare var MyGlobalLibrary: {
  version: string;
  init(options: {
    container: string;
    theme: 'light' | 'dark';
  }): void;
  destroy(): void;
};

// 扩展Window对象
declare global {
  interface Window {
    MyGlobalLibrary: typeof MyGlobalLibrary;
    gtag: (
      command: 'config' | 'event',
      targetId: string,
      config?: any
    ) => void;
  }
}
```

---

## 7. 编译配置

### Q17: tsconfig.json的主要配置项有哪些？如何配置？
**回答要点：**

**基础配置结构：**
```json
{
  "compilerOptions": {
    // 基础选项
    "target": "ES2018",                 // 编译目标版本
    "lib": ["ES2018", "DOM"],          // 包含的库文件
    "module": "commonjs",              // 模块系统
    "outDir": "./dist",                // 输出目录
    "rootDir": "./src",                // 根目录
    
    // 严格检查选项
    "strict": true,                    // 启用所有严格检查
    "noImplicitAny": true,            // 禁止隐式any
    "strictNullChecks": true,         // 严格空值检查
    "strictFunctionTypes": true,      // 严格函数类型检查
    "noImplicitReturns": true,        // 确保函数有返回值
    
    // 模块解析选项
    "moduleResolution": "node",       // 模块解析策略
    "baseUrl": "./",                  // 基础路径
    "paths": {                        // 路径映射
      "@/*": ["src/*"],
      "@utils/*": ["src/utils/*"]
    },
    
    // 代码生成选项
    "sourceMap": true,                // 生成源映射
    "declaration": true,              // 生成声明文件
    "declarationMap": true,           // 声明文件源映射
    "removeComments": false,          // 移除注释
    
    // 高级选项
    "skipLibCheck": true,             // 跳过声明文件检查
    "forceConsistentCasingInFileNames": true,  // 强制文件名大小写一致
    "resolveJsonModule": true,        // 解析JSON模块
    "allowSyntheticDefaultImports": true,      // 允许合成默认导入
    "esModuleInterop": true          // ES模块互操作
  },
  
  "include": [                        // 包含的文件
    "src/**/*",
    "types/**/*"
  ],
  
  "exclude": [                        // 排除的文件
    "node_modules",
    "dist",
    "**/*.spec.ts"
  ],
  
  "files": [                          // 明确指定的文件
    "./src/main.ts"
  ]
}
```

**环境特定配置：**
```json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "target": "ES5",                  // 兼容老浏览器
    "lib": ["ES6", "DOM"],
    "moduleResolution": "node",
    "allowJs": true,                  // 允许JS文件
    "checkJs": false,                 // 不检查JS文件
    "jsx": "react-jsx",              // JSX处理方式
    "experimentalDecorators": true,   // 启用装饰器
    "emitDecoratorMetadata": true,    // 装饰器元数据
    
    // 路径别名
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@services/*": ["src/services/*"],
      "@types/*": ["src/types/*"]
    }
  },
  
  // 项目引用（适合大型项目）
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/ui" }
  ]
}
```

**常用配置模板：**

**React项目配置：**
```json
{
  "compilerOptions": {
    "target": "ES5",
    "lib": ["DOM", "DOM.Iterable", "ES6"],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

**Node.js项目配置：**
```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "commonjs",
    "lib": ["ES2018"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "types": ["node"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Q18: 如何优化TypeScript编译性能？
**回答要点：**

**编译选项优化：**
```json
{
  "compilerOptions": {
    // 跳过声明文件类型检查
    "skipLibCheck": true,
    
    // 启用增量编译
    "incremental": true,
    "tsBuildInfoFile": "./.tscache/buildinfo",
    
    // 仅类型检查，不生成JS文件
    "noEmit": true,
    
    // 启用项目引用
    "composite": true,
    
    // 使用更快的模块解析
    "moduleResolution": "node",
    
    // 禁用不必要的检查
    "noStrictGenericChecks": true
  }
}
```

**项目结构优化：**
```json
// 主项目 tsconfig.json
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/ui" },
    { "path": "./packages/utils" }
  ]
}

// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}
```

**开发时优化：**
```typescript
// 使用类型导入
import type { User, Config } from './types';
import { processUser } from './utils';  // 仅运行时需要的导入

// 避免复杂的条件类型
// ❌ 复杂类型计算
type ComplexType<T> = T extends Record<string, infer U> 
  ? U extends Array<infer V> 
    ? V extends { id: infer K } 
      ? K extends string 
        ? DoSomethingComplex<K> 
        : never 
      : never 
    : never 
  : never;

// ✅ 简化类型定义
type SimpleType<T> = T extends Record<string, Array<{ id: string }>> 
  ? string 
  : never;
```

**构建工具集成：**
```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              transpileOnly: true,  // 仅转译，不类型检查
              experimentalWatchApi: true  // 实验性监听API
            }
          }
        ]
      }
    ]
  },
  plugins: [
    // 在单独进程中进行类型检查
    new ForkTsCheckerWebpackPlugin({
      typescript: {
        diagnosticOptions: {
          semantic: true,
          syntactic: true,
        },
      },
    }),
  ]
};
```

---

## 8. 实战应用

### Q19: 如何在React项目中使用TypeScript？
**回答要点：**

**基础组件类型定义：**
```typescript
import React, { useState, useEffect, useCallback } from 'react';

// Props接口定义
interface ButtonProps {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  onClick?: (event: React.MouseEvent<HTMLButtonElement>) => void;
}

// 函数组件
const Button: React.FC<ButtonProps> = ({
  children,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  onClick
}) => {
  return (
    <button
      className={`btn btn-${variant} btn-${size}`}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  );
};

// 泛型组件
interface ListProps<T> {
  items: T[];
  keyExtractor: (item: T) => string | number;
  renderItem: (item: T, index: number) => React.ReactNode;
  loading?: boolean;
  emptyMessage?: string;
}

function List<T>({
  items,
  keyExtractor,
  renderItem,
  loading = false,
  emptyMessage = '暂无数据'
}: ListProps<T>): React.ReactElement {
  if (loading) {
    return <div>加载中...</div>;
  }

  if (items.length === 0) {
    return <div>{emptyMessage}</div>;
  }

  return (
    <ul>
      {items.map((item, index) => (
        <li key={keyExtractor(item)}>
          {renderItem(item, index)}
        </li>
      ))}
    </ul>
  );
}
```

**Hooks类型定义：**
```typescript
import { useState, useEffect, useReducer, useContext } from 'react';

// useState类型推断
const [count, setCount] = useState(0);  // number类型
const [user, setUser] = useState<User | null>(null);  // 显式类型

// 自定义Hook
function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = useCallback((value: T | ((val: T) => T)) => {
    try {
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(`Error saving to localStorage:`, error);
    }
  }, [key, storedValue]);

  return [storedValue, setValue] as const;
}

// useReducer类型定义
interface CounterState {
  count: number;
}

type CounterAction = 
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'set'; payload: number };

function counterReducer(state: CounterState, action: CounterAction): CounterState {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'set':
      return { count: action.payload };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });

  return (
    <div>
      <span>{state.count}</span>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </div>
  );
}
```

**Context类型定义：**
```typescript
import React, { createContext, useContext, useReducer } from 'react';

// 用户状态类型
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

interface AuthState {
  user: User | null;
  loading: boolean;
  error: string | null;
}

type AuthAction =
  | { type: 'LOGIN_START' }
  | { type: 'LOGIN_SUCCESS'; payload: User }
  | { type: 'LOGIN_ERROR'; payload: string }
  | { type: 'LOGOUT' };

// Context类型定义
interface AuthContextType {
  state: AuthState;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

// Provider组件
export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [state, dispatch] = useReducer(authReducer, {
    user: null,
    loading: false,
    error: null
  });

  const login = async (email: string, password: string) => {
    dispatch({ type: 'LOGIN_START' });
    try {
      const user = await authService.login(email, password);
      dispatch({ type: 'LOGIN_SUCCESS', payload: user });
    } catch (error) {
      dispatch({ type: 'LOGIN_ERROR', payload: error.message });
    }
  };

  const logout = () => {
    authService.logout();
    dispatch({ type: 'LOGOUT' });
  };

  return (
    <AuthContext.Provider value={{ state, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

// 自定义Hook
export const useAuth = () => {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

### Q20: 如何设计一个类型安全的API客户端？
**回答要点：**

**基础API客户端设计：**
```typescript
// 基础类型定义
interface ApiResponse<T> {
  data: T;
  message: string;
  status: number;
}

interface ApiError {
  message: string;
  status: number;
  code?: string;
}

interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
}

// HTTP方法类型
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE' | 'PATCH';

// 请求配置
interface RequestConfig {
  headers?: Record<string, string>;
  params?: Record<string, any>;
  timeout?: number;
}

// API客户端类
class ApiClient {
  private baseURL: string;
  private defaultHeaders: Record<string, string>;

  constructor(baseURL: string, defaultHeaders: Record<string, string> = {}) {
    this.baseURL = baseURL;
    this.defaultHeaders = {
      'Content-Type': 'application/json',
      ...defaultHeaders
    };
  }

  private async request<T>(
    method: HttpMethod,
    endpoint: string,
    data?: any,
    config: RequestConfig = {}
  ): Promise<ApiResponse<T>> {
    const url = `${this.baseURL}${endpoint}`;
    const headers = {
      ...this.defaultHeaders,
      ...config.headers
    };

    try {
      const response = await fetch(url, {
        method,
        headers,
        body: data ? JSON.stringify(data) : undefined,
        signal: config.timeout ? AbortSignal.timeout(config.timeout) : undefined
      });

      if (!response.ok) {
        throw new ApiError({
          message: `HTTP Error: ${response.statusText}`,
          status: response.status
        });
      }

      return await response.json();
    } catch (error) {
      if (error instanceof ApiError) {
        throw error;
      }
      throw new ApiError({
        message: error instanceof Error ? error.message : 'Unknown error',
        status: 0
      });
    }
  }

  // 泛型HTTP方法
  async get<T>(endpoint: string, config?: RequestConfig): Promise<ApiResponse<T>> {
    return this.request<T>('GET', endpoint, undefined, config);
  }

  async post<T, D = any>(endpoint: string, data: D, config?: RequestConfig): Promise<ApiResponse<T>> {
    return this.request<T>('POST', endpoint, data, config);
  }

  async put<T, D = any>(endpoint: string, data: D, config?: RequestConfig): Promise<ApiResponse<T>> {
    return this.request<T>('PUT', endpoint, data, config);
  }

  async delete<T>(endpoint: string, config?: RequestConfig): Promise<ApiResponse<T>> {
    return this.request<T>('DELETE', endpoint, undefined, config);
  }
}
```

**领域特定的API服务：**
```typescript
// 用户相关类型
interface User {
  id: number;
  name: string;
  email: string;
  avatar?: string;
  createdAt: string;
  updatedAt: string;
}

interface CreateUserRequest {
  name: string;
  email: string;
  password: string;
}

interface UpdateUserRequest {
  name?: string;
  email?: string;
  avatar?: string;
}

interface UserQuery {
  page?: number;
  limit?: number;
  search?: string;
  role?: string;
}

// 用户API服务
class UserService {
  constructor(private apiClient: ApiClient) {}

  async getUsers(query: UserQuery = {}): Promise<PaginatedResponse<User>> {
    const response = await this.apiClient.get<PaginatedResponse<User>>('/users', {
      params: query
    });
    return response.data;
  }

  async getUserById(id: number): Promise<User> {
    const response = await this.apiClient.get<User>(`/users/${id}`);
    return response.data;
  }

  async createUser(userData: CreateUserRequest): Promise<User> {
    const response = await this.apiClient.post<User, CreateUserRequest>('/users', userData);
    return response.data;
  }

  async updateUser(id: number, userData: UpdateUserRequest): Promise<User> {
    const response = await this.apiClient.put<User, UpdateUserRequest>(`/users/${id}`, userData);
    return response.data;
  }

  async deleteUser(id: number): Promise<void> {
    await this.apiClient.delete<void>(`/users/${id}`);
  }
}

// 使用示例
const apiClient = new ApiClient('https://api.example.com', {
  'Authorization': 'Bearer token'
});

const userService = new UserService(apiClient);

// 类型安全的API调用
async function example() {
  try {
    // 获取用户列表
    const users = await userService.getUsers({ page: 1, limit: 10 });
    console.log(users.data); // User[]类型

    // 创建用户
    const newUser = await userService.createUser({
      name: '张三',
      email: 'zhangsan@example.com',
      password: '123456'
    });
    console.log(newUser.id); // number类型

    // 更新用户
    const updatedUser = await userService.updateUser(newUser.id, {
      name: '李四'  // 只能传入UpdateUserRequest中定义的字段
    });

  } catch (error) {
    if (error instanceof ApiError) {
      console.error(`API Error: ${error.message}, Status: ${error.status}`);
    }
  }
}
```

**高级特性 - 请求/响应拦截器：**
```typescript
type RequestInterceptor = (config: RequestConfig) => RequestConfig | Promise<RequestConfig>;
type ResponseInterceptor<T> = (response: ApiResponse<T>) => ApiResponse<T> | Promise<ApiResponse<T>>;
type ErrorInterceptor = (error: ApiError) => ApiError | Promise<ApiError>;

class AdvancedApiClient extends ApiClient {
  private requestInterceptors: RequestInterceptor[] = [];
  private responseInterceptors: ResponseInterceptor<any>[] = [];
  private errorInterceptors: ErrorInterceptor[] = [];

  addRequestInterceptor(interceptor: RequestInterceptor): void {
    this.requestInterceptors.push(interceptor);
  }

  addResponseInterceptor<T>(interceptor: ResponseInterceptor<T>): void {
    this.responseInterceptors.push(interceptor);
  }

  addErrorInterceptor(interceptor: ErrorInterceptor): void {
    this.errorInterceptors.push(interceptor);
  }

  protected async request<T>(
    method: HttpMethod,
    endpoint: string,
    data?: any,
    config: RequestConfig = {}
  ): Promise<ApiResponse<T>> {
    // 应用请求拦截器
    for (const interceptor of this.requestInterceptors) {
      config = await interceptor(config);
    }

    try {
      let response = await super.request<T>(method, endpoint, data, config);

      // 应用响应拦截器
      for (const interceptor of this.responseInterceptors) {
        response = await interceptor(response);
      }

      return response;
    } catch (error) {
      let apiError = error as ApiError;

      // 应用错误拦截器
      for (const interceptor of this.errorInterceptors) {
        apiError = await interceptor(apiError);
      }

      throw apiError;
    }
  }
}

// 使用拦截器
const advancedClient = new AdvancedApiClient('https://api.example.com');

// 添加认证拦截器
advancedClient.addRequestInterceptor((config) => {
  const token = localStorage.getItem('auth_token');
  if (token) {
    config.headers = {
      ...config.headers,
      'Authorization': `Bearer ${token}`
    };
  }
  return config;
});

// 添加错误处理拦截器
advancedClient.addErrorInterceptor((error) => {
  if (error.status === 401) {
    // 重定向到登录页
    window.location.href = '/login';
  }
  return error;
});
```

---

## 9. 性能优化

### Q21: TypeScript编译性能如何优化？有哪些最佳实践？
**回答要点：**

**编译器选项优化：**
```json
{
  "compilerOptions": {
    // 跳过声明文件的类型检查
    "skipLibCheck": true,
    
    // 启用增量编译
    "incremental": true,
    "tsBuildInfoFile": ".tscache/main.tsbuildinfo",
    
    // 启用项目引用
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    
    // 更快的模块解析
    "moduleResolution": "node",
    
    // 仅进行类型检查，不输出文件
    "noEmit": true,
    
    // 禁用一些耗时的检查
    "noStrictGenericChecks": true,
    "suppressExcessPropertyErrors": true,
    
    // 使用更快的文件监听
    "assumeChangesOnlyAffectDirectDependencies": true
  }
}
```

**项目结构优化 - 项目引用：**
```json
// 根目录 tsconfig.json
{
  "files": [],
  "references": [
    { "path": "./packages/shared" },
    { "path": "./packages/client" },
    { "path": "./packages/server" }
  ]
}

// packages/shared/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}

// packages/client/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "declaration": true
  },
  "references": [
    { "path": "../shared" }
  ],
  "include": ["src/**/*"]
}
```

**类型定义优化：**
```typescript
// ❌ 避免过度复杂的类型计算
type VeryComplexType<T> = T extends Record<string, infer U>
  ? U extends Array<infer V>
    ? V extends { [K in keyof V]: infer W }
      ? W extends string
        ? ComputeSomethingVeryExpensive<W>
        : never
      : never
    : never
  : never;

// ✅ 简化类型定义
type SimpleType<T> = T extends Record<string, Array<{ id: string }>>
  ? string
  : never;

// ❌ 避免递归过深的类型
type DeepRecursive<T> = {
  [K in keyof T]: T[K] extends object
    ? DeepRecursive<T[K]>  // 可能导致栈溢出
    : T[K];
};

// ✅ 限制递归深度
type DeepRecursive<T, Depth extends number = 5> = Depth extends 0
  ? T
  : {
      [K in keyof T]: T[K] extends object
        ? DeepRecursive<T[K], Prev<Depth>>
        : T[K];
    };

// 避免过度使用条件类型
// ❌ 复杂条件类型链
type ComplexChain<T> = T extends A ? X : T extends B ? Y : T extends C ? Z : never;

// ✅ 使用映射或函数重载
interface TypeMap {
  A: X;
  B: Y;
  C: Z;
}
type SimpleChain<T extends keyof TypeMap> = TypeMap[T];
```

**开发时优化策略：**
```typescript
// 使用 import type 进行纯类型导入
import type { User, Config } from './types';
import { processUser } from './utils';  // 运行时导入

// 避免导入大型模块的类型
// ❌ 导入整个大型库
import { SomeLargeLibrary } from 'large-library';
type MyType = SomeLargeLibrary.SomeType;

// ✅ 仅导入需要的类型
import type { SomeType } from 'large-library/types';

// 使用声明文件而不是实现
// types/api.d.ts
export interface ApiResponse<T> {
  data: T;
  status: number;
}

export declare function fetchData<T>(url: string): Promise<ApiResponse<T>>;

// 而不是在主文件中定义复杂类型
```

### Q22: 如何处理TypeScript中的循环依赖问题？
**回答要点：**

**循环依赖的识别：**
```bash
# 使用工具检测循环依赖
npm install -D madge
npx madge --circular --extensions ts ./src

# 或使用 dpdm
npm install -D dpdm
npx dpdm --circular ./src/index.ts
```

**常见循环依赖场景：**
```typescript
// ❌ 问题：A.ts 和 B.ts 相互导入
// A.ts
import { B } from './B';
export class A {
  b: B;
}

// B.ts
import { A } from './A';
export class B {
  a: A;
}
```

**解决方案一：提取公共类型**
```typescript
// types.ts
export interface IUser {
  id: number;
  name: string;
  posts: IPost[];
}

export interface IPost {
  id: number;
  title: string;
  author: IUser;
}

// user.ts
import type { IUser, IPost } from './types';
export class User implements IUser {
  id: number;
  name: string;
  posts: IPost[];
}

// post.ts
import type { IUser, IPost } from './types';
export class Post implements IPost {
  id: number;
  title: string;
  author: IUser;
}
```

**解决方案二：延迟导入**
```typescript
// user.ts
import type { Post } from './post';

export class User {
  id: number;
  name: string;
  
  async getPosts(): Promise<Post[]> {
    const { Post } = await import('./post');  // 动态导入
    // 逻辑处理
    return [];
  }
}

// post.ts  
import type { User } from './user';

export class Post {
  id: number;
  title: string;
  
  async getAuthor(): Promise<User> {
    const { User } = await import('./user');  // 动态导入
    // 逻辑处理
    return new User();
  }
}
```

**解决方案三：依赖注入**
```typescript
// interfaces.ts
export interface IUserService {
  getUserById(id: number): Promise<User>;
}

export interface IPostService {
  getPostsByUserId(userId: number): Promise<Post[]>;
}

// user.ts
import type { IPostService } from './interfaces';

export class UserService implements IUserService {
  constructor(private postService: IPostService) {}
  
  async getUserWithPosts(id: number) {
    const user = await this.getUserById(id);
    const posts = await this.postService.getPostsByUserId(id);
    return { ...user, posts };
  }
}

// post.ts
import type { IUserService } from './interfaces';

export class PostService implements IPostService {
  constructor(private userService: IUserService) {}
  
  async getPostWithAuthor(id: number) {
    const post = await this.getPostById(id);
    const author = await this.userService.getUserById(post.authorId);
    return { ...post, author };
  }
}

// main.ts - 组装依赖
import { UserService } from './user';
import { PostService } from './post';

const userService = new UserService(null as any);  // 临时
const postService = new PostService(userService);
(userService as any).postService = postService;  // 注入依赖
```

**解决方案四：重新设计模块结构**
```typescript
// 重构前的问题结构
// user.ts ↔ post.ts (循环依赖)

// 重构后的结构
// models/
//   ├── user.ts
//   ├── post.ts
//   └── index.ts
// services/
//   ├── user-service.ts
//   ├── post-service.ts
//   └── index.ts

// models/user.ts
export interface User {
  id: number;
  name: string;
}

// models/post.ts  
export interface Post {
  id: number;
  title: string;
  authorId: number;
}

// services/user-service.ts
import type { User } from '../models/user';
import type { Post } from '../models/post';
import { PostService } from './post-service';

export class UserService {
  constructor(private postService: PostService) {}
  
  async getUserWithPosts(id: number): Promise<User & { posts: Post[] }> {
    const user = await this.getUser(id);
    const posts = await this.postService.getPostsByUserId(id);
    return { ...user, posts };
  }
}
```

---

## 10. 工具链集成

### Q23: TypeScript如何与现代构建工具集成？
**回答要点：**

**webpack集成：**
```javascript
// webpack.config.js
const path = require('path');

module.exports = {
  entry: './src/index.ts',
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              transpileOnly: true,  // 加速构建，类型检查交给插件
              configFile: path.resolve(__dirname, 'tsconfig.json')
            }
          }
        ],
        exclude: /node_modules/,
      },
    ],
  },
  resolve: {
    extensions: ['.tsx', '.ts', '.js'],
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@components': path.resolve(__dirname, 'src/components')
    }
  },
  plugins: [
    // 类型检查插件
    new (require('fork-ts-checker-webpack-plugin'))({
      typescript: {
        diagnosticOptions: {
          semantic: true,
          syntactic: true,
        },
        mode: 'write-references',
      },
    }),
  ],
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```

**Vite集成：**
```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { resolve } from 'path';

export default defineConfig({
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
      '@components': resolve(__dirname, 'src/components'),
      '@utils': resolve(__dirname, 'src/utils')
    }
  },
  build: {
    target: 'es2015',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          utils: ['lodash', 'date-fns']
        }
      }
    }
  },
  esbuild: {
    // TypeScript编译选项
    target: 'es2015',
    keepNames: true
  }
});

// tsconfig.json 配置路径映射
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@utils/*": ["src/utils/*"]
    }
  }
}
```

**ESLint + TypeScript集成：**
```json
// .eslintrc.json
{
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2020,
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint"],
  "extends": [
    "eslint:recommended",
    "@typescript-eslint/recommended",
    "@typescript-eslint/recommended-requiring-type-checking"
  ],
  "rules": {
    // TypeScript特定规则
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "@typescript-eslint/no-empty-function": "off",
    "@typescript-eslint/no-non-null-assertion": "warn",
    
    // 严格类型检查
    "@typescript-eslint/strict-boolean-expressions": "error",
    "@typescript-eslint/prefer-nullish-coalescing": "error",
    "@typescript-eslint/prefer-optional-chain": "error",
    
    // 命名规范
    "@typescript-eslint/naming-convention": [
      "error",
      {
        "selector": "interface",
        "format": ["PascalCase"],
        "prefix": ["I"]
      },
      {
        "selector": "typeAlias",
        "format": ["PascalCase"]
      },
      {
        "selector": "enum",
        "format": ["PascalCase"]
      }
    ]
  }
}
```

**Prettier + TypeScript集成：**
```json
// .prettierrc
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "avoid"
}

// package.json scripts
{
  "scripts": {
    "type-check": "tsc --noEmit",
    "type-check:watch": "npm run type-check -- --watch",
    "build": "npm run type-check && webpack --mode production",
    "lint": "eslint 'src/**/*.{ts,tsx}'",
    "lint:fix": "eslint 'src/**/*.{ts,tsx}' --fix",
    "format": "prettier --write 'src/**/*.{ts,tsx,json,css,md}'"
  }
}
```

### Q24: 如何在TypeScript项目中设置测试环境？
**回答要点：**

**Jest + TypeScript配置：**
```json
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src'],
  testMatch: [
    '**/__tests__/**/*.+(ts|tsx|js)',
    '**/*.(test|spec).+(ts|tsx|js)'
  ],
  transform: {
    '^.+\\.(ts|tsx)$': 'ts-jest',
  },
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
  ],
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@components/(.*)$': '<rootDir>/src/components/$1'
  },
  setupFilesAfterEnv: ['<rootDir>/src/test/setupTests.ts']
};

// tsconfig.json
{
  "compilerOptions": {
    "types": ["jest", "@testing-library/jest-dom"]
  }
}

// src/test/setupTests.ts
import '@testing-library/jest-dom';
```

**类型安全的测试代码：**
```typescript
// utils/math.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error('Cannot divide by zero');
  }
  return a / b;
}

// utils/__tests__/math.test.ts
import { add, divide } from '../math';

describe('Math utilities', () => {
  describe('add', () => {
    it('should add two numbers correctly', () => {
      // TypeScript确保类型安全
      const result = add(2, 3);
      expect(result).toBe(5);
      expect(typeof result).toBe('number');
    });

    it('should handle negative numbers', () => {
      expect(add(-1, 1)).toBe(0);
    });
  });

  describe('divide', () => {
    it('should divide two numbers correctly', () => {
      expect(divide(10, 2)).toBe(5);
    });

    it('should throw error when dividing by zero', () => {
      expect(() => divide(10, 0)).toThrow('Cannot divide by zero');
    });
  });
});

// 测试异步函数
async function fetchUser(id: number): Promise<{ id: number; name: string }> {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
}

// __tests__/api.test.ts
import { fetchUser } from '../api';

// Mock fetch
global.fetch = jest.fn();

describe('API functions', () => {
  beforeEach(() => {
    (fetch as jest.MockedFunction<typeof fetch>).mockClear();
  });

  it('should fetch user data', async () => {
    const mockUser = { id: 1, name: 'John Doe' };
    
    (fetch as jest.MockedFunction<typeof fetch>).mockResolvedValueOnce({
      json: async () => mockUser,
    } as Response);

    const user = await fetchUser(1);
    
    expect(fetch).toHaveBeenCalledWith('/api/users/1');
    expect(user).toEqual(mockUser);
  });
});
```

**React组件测试：**
```typescript
// components/Button.tsx
import React from 'react';

interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
  variant?: 'primary' | 'secondary';
}

export const Button: React.FC<ButtonProps> = ({
  children,
  onClick,
  disabled = false,
  variant = 'primary'
}) => {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`btn btn--${variant}`}
      data-testid="button"
    >
      {children}
    </button>
  );
};

// components/__tests__/Button.test.tsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from '../Button';

describe('Button component', () => {
  it('should render children correctly', () => {
    render(<Button>Click me</Button>);
    
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('should call onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('should be disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    
    const button = screen.getByRole('button');
    expect(button).toBeDisabled();
  });

  it('should apply correct CSS class based on variant', () => {
    render(<Button variant="secondary">Click me</Button>);
    
    const button = screen.getByRole('button');
    expect(button).toHaveClass('btn--secondary');
  });
});
```

**类型断言和Mock类型：**
```typescript
// 创建类型安全的Mock
interface ApiService {
  getUser(id: number): Promise<User>;
  updateUser(id: number, data: Partial<User>): Promise<User>;
}

const mockApiService: jest.Mocked<ApiService> = {
  getUser: jest.fn(),
  updateUser: jest.fn(),
};

// 使用Mock
describe('UserService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should get user data', async () => {
    const mockUser: User = { id: 1, name: 'John' };
    mockApiService.getUser.mockResolvedValue(mockUser);

    const userService = new UserService(mockApiService);
    const result = await userService.getUserById(1);

    expect(mockApiService.getUser).toHaveBeenCalledWith(1);
    expect(result).toEqual(mockUser);
  });
});

// 自定义匹配器类型
declare global {
  namespace jest {
    interface Matchers<R> {
      toBeValidUser(): R;
    }
  }
}

expect.extend({
  toBeValidUser(received: any) {
    const pass = 
      typeof received === 'object' &&
      typeof received.id === 'number' &&
      typeof received.name === 'string';

    return {
      message: () => 
        `expected ${received} to be a valid user object`,
      pass,
    };
  },
});

// 使用自定义匹配器
it('should return valid user', async () => {
  const user = await getUser(1);
  expect(user).toBeValidUser();
});
```

---

## 总结

这份TypeScript面试准备文档涵盖了从基础概念到高级应用的各个方面，包括：

- **基础知识**：TypeScript概念、类型系统、编译原理
- **核心特性**：泛型、接口、类、高级类型、模块系统
- **工程化**：配置优化、性能优化、工具链集成
- **实战应用**：React集成、API设计、测试环境
- **最佳实践**：代码组织、类型设计、性能考虑

每个知识点都提供了理论解释和实际代码示例，帮助深入理解TypeScript的工作原理和实际应用。建议：

1. **循序渐进**：从基础类型开始，逐步深入高级特性
2. **实践验证**：在实际项目中应用所学知识
3. **类型思维**：培养类型安全的编程思维
4. **工具熟练**：掌握相关开发工具和配置
5. **持续学习**：关注TypeScript新版本特性和最佳实践

祝面试成功！🚀
