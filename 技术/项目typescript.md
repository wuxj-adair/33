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

## 3. 基于Vue 3 + Vite项目的TypeScript实践

### 3.1 项目配置与构建工具

#### 3.1.1 Vite + TypeScript配置

本项目使用Vite作为构建工具，以下是关键的TypeScript配置：

**tsconfig.json配置详解：**
```json
{
  "compilerOptions": {
    "target": "ESNext",               // 编译目标，使用最新ES特性
    "useDefineForClassFields": true,  // 使用标准类字段定义
    "module": "ESNext",              // 模块系统
    "moduleResolution": "Node",      // Node.js模块解析
    "strict": true,                   // 启用严格模式
    "jsx": "preserve",               // Vue单文件组件JSX处理
    "sourceMap": true,               // 生成源码映射
    "resolveJsonModule": true,       // 支持导入JSON文件
    "isolatedModules": true,         // 每个文件作为独立模块
    "esModuleInterop": true,         // ES模块互操作性
    "lib": ["ESNext", "DOM"],        // 包含的库文件
    "skipLibCheck": true,            // 跳过声明文件类型检查
    "baseUrl": ".",                  // 基础URL
    "paths": {
      "@/*": ["./src/*"]             // 路径别名配置
    },
    "allowJs": true                  // 允许JS文件
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.d.ts", 
    "src/**/*.tsx",
    "src/**/*.vue"                   // 包含Vue单文件组件
  ],
  "references": [{ "path": "./tsconfig.node.json" }]  // 项目引用
}
```

### 3.2 Vue 3 + TypeScript最佳实践

#### 3.2.1 Composition API与TypeScript

**基础组件定义：**
```vue
<script setup lang="ts">
import { ref, reactive, computed, watch, onMounted } from 'vue'
import type { Ref } from 'vue'

// 1. 基础类型定义
interface User {
  id: string
  name: string
  email?: string
}

// 2. Props接口定义（项目实际用法）
interface Props {
  user: User
  ecuIdWithHelpIconArray: string[]
  selected?: boolean
}

// 3. 使用泛型定义Props
const props = defineProps<Props>()

// 4. 响应式数据
const isSelected = ref(props.selected || false)
const userData = reactive<User>({
  id: '',
  name: '',
  email: undefined
})

// 5. 计算属性（自动类型推断）
const displayName = computed(() => 
  userData.name || '未知用户'
)

// 6. 监听器
watch(() => props.selected, (newVal: boolean | undefined) => {
  isSelected.value = newVal || false
}, { immediate: false })

// 7. 生命周期钩子
onMounted(() => {
  console.log('组件挂载完成')
})
</script>
```

#### 3.2.2 Emit事件定义

```vue
<script setup lang="ts">
// 1. 基础emit定义
const emit = defineEmits<{
  'update:selected': [value: boolean]
  'user-click': [user: User, event: MouseEvent]
  'load-complete': []
}>()

// 2. 事件处理函数
function handleUserClick(event: MouseEvent) {
  emit('user-click', userData, event)
}

function updateSelection(selected: boolean) {
  emit('update:selected', selected)
}
</script>
```

#### 3.2.3 Dependency Injection模式

```vue
<script setup lang="ts">
// 提供者组件（父组件）
interface SelectedState {
  updateSelected: (ecuId: string, newVal: boolean) => void
  getSelectedCount: () => number
}

const selectedState: SelectedState = {
  updateSelected: (ecuId: string, newVal: boolean) => {
    // 更新选中状态逻辑
  },
  getSelectedCount: () => {
    return selectedItems.length
  }
}

provide('selectedState', selectedState)

// 消费者组件（子组件）
const { updateSelected, getSelectedCount } = inject('selectedState') as SelectedState
</script>
```

### 3.3 业务类型定义系统

#### 3.3.1 数据流相关类型

```typescript
// types/dataflowinfo.d.ts
export interface IDataFlowInfoQuery {
  language: string
  modelID: string
  engChasNoRpo: string
  ovwDgmID: string
  sn: string
  psw: string
}

export interface IDataFlowInfo {
  sysInfo: Array<ISysInfo>
  liveDataInfo: Array<ILiveDataInfo>
}

export interface ISysInfo {
  ecuId: string
  sysDgmID: string
}

export interface ILiveDataInfo {
  livDatID: string
  livDatDgmID: string
  livDatName: string
  livDatAbbr: string
  standVal: string
}
```

#### 3.3.2 ECU相关类型

```typescript
// types/ecuInfo.d.ts
export interface IEcuInfo {
  ecuID: string
  iconCode: string
  ecuName?: string
  status?: 'online' | 'offline' | 'testing'
}

// types/busEcu.d.ts
export interface IBusEcuInfo extends IEcuInfo {
  ecuId: string
  ecuShortName: string
  nPingTotalCnt: number
  nPingResponseCnt: number
  pingStatus: 0 | 1 | 2  // 字面量联合类型
}
```

### 3.4 D3.js与TypeScript集成

#### 3.4.1 D3类型定义与使用

```vue
<script setup lang="ts">
import * as d3 from 'd3'
import type { Selection, BaseType } from 'd3'

// 1. D3选择器类型定义
type SVGSelection = Selection<SVGSVGElement, unknown, null, undefined>
type GroupSelection = Selection<SVGGElement, unknown, null, undefined>

// 2. 数据可视化相关常量（使用const assertions）
const CONSTANTS = {
  ARROW_SPACING: 60,
  ARROW_LENGTH: 15,
  FAN_ANIMATION_DURATION: '0.5s',
  DEFAULT_SVG_HEIGHT: 430,
  DEFAULT_SVG_WIDTH: '100%'
} as const

const FONT_STYLES = {
  BOLD: " style='font-weight:bold'",
  BLACK_COLOR: " fill='#001021'",
  RED_COLOR: " fill='#E60200'",
  GRAY_COLOR: "fill: rgba(0, 16, 33, 0.4);"
} as const

// 3. 字面量类型定义
type BooleanStringType = '0' | '1'
type FontStyleKey = keyof typeof FONT_STYLES

// 4. SVG操作函数
const createSVGElement = (container: HTMLElement): SVGSelection => {
  return d3.select(container)
    .append('svg')
    .attr('width', CONSTANTS.DEFAULT_SVG_WIDTH)
    .attr('height', CONSTANTS.DEFAULT_SVG_HEIGHT)
}

// 5. 事件处理函数类型
type ElementClickHandler = (element: Element) => void

const handleElementClick: ElementClickHandler = (element) => {
  const elementType = element.tagName.toLowerCase()
  console.log(`点击了${elementType}元素`)
}

// 6. 异步SVG加载
const loadSVG = async (svgPath: string): Promise<Document> => {
  try {
    const xml = await d3.xml(svgPath)
    return xml
  } catch (error) {
    console.error('SVG加载失败:', error)
    throw new Error(`无法加载SVG: ${svgPath}`)
  }
}
</script>
```

### 3.5 自动导入配置与类型声明

#### 3.5.1 unplugin-auto-import配置

项目使用`unplugin-auto-import`自动导入Vue和Vue Router的API，生成的类型声明：

```typescript
// auto-import.d.ts （自动生成）
declare global {
  const ref: typeof import('vue')['ref']
  const reactive: typeof import('vue')['reactive']
  const computed: typeof import('vue')['computed']
  const watch: typeof import('vue')['watch']
  const onMounted: typeof import('vue')['onMounted']
  const useRoute: typeof import('vue-router')['useRoute']
  const useRouter: typeof import('vue-router')['useRouter']
  // ... 更多自动导入的API
}

// 类型重导出
export type { 
  Component, 
  ComputedRef, 
  Ref, 
  VNode 
} from 'vue'
```

### 3.6 工具函数与泛型应用

#### 3.6.1 数组去重泛型函数

```typescript
// 项目实际使用的泛型工具函数
/**
 * 根据指定字段数组去重数组元素
 */
function uniqueByFields<T>(
  arr: T[], 
  fields: (keyof T)[]
): T[] {
  const seen = new Set<string>()
  return arr.filter((item: T) => {
    const key = fields
      .map(field => item[field]?.toString() ?? '')
      .join('|')
    if (!seen.has(key)) {
      seen.add(key)
      return true
    }
    return false
  })
}

// 使用示例
interface EcuItem {
  id: string
  name: string
  type: string
}

const ecuList: EcuItem[] = [
  { id: '1', name: 'ECU1', type: 'engine' },
  { id: '2', name: 'ECU2', type: 'engine' },
  { id: '1', name: 'ECU1', type: 'engine' }, // 重复项
]

const uniqueEcus = uniqueByFields(ecuList, ['id', 'type'])
```

#### 3.6.2 深度比较工具函数

```typescript
/**
 * 使用JSON字符串化方式比较两个对象是否相等
 */
function deepEqualUsingJSON(obj1: object, obj2: object): boolean {
  return JSON.stringify(obj1) === JSON.stringify(obj2)
}

// 更安全的深度比较（处理循环引用）
function safeDeepEqual<T>(obj1: T, obj2: T): boolean {
  try {
    return JSON.stringify(obj1) === JSON.stringify(obj2)
  } catch (error) {
    console.warn('对象比较失败，可能包含循环引用:', error)
    return false
  }
}
```

### 3.7 路由类型安全

#### 3.7.1 路由参数类型定义

```typescript
// 路由查询参数接口
interface RouteQuery {
  language?: string
  model?: string
  ecuId?: string
  testId?: string
}

// 路由组件中的使用
const route = useRoute()
const router = useRouter()

// 类型安全的路由参数获取
const language = ref(route.query.language as string || 'en')
const model = ref(route.query.model as string || 'hvInsulationTest')

// 类型安全的路由跳转
const navigateToTesting = () => {
  router.push({
    name: 'insulationTesting',
    query: {
      model: model.value,
      clickedList: JSON.stringify(selectedItems)
    }
  })
}
```

### 3.8 API请求类型安全

#### 3.8.1 API接口类型定义

```typescript
// types/index.ts
export interface QueryParams {
  [key: string]: any
}

export interface ResponseData {
  [key: string]: any
}

// 具体API接口类型
export interface IPartLocateInfoQuery {
  language: string
  modelId: string
  partId: string
}

export interface ApiFunctionalTestingResponse {
  functionalTestings: FunctionalTesting[]
}

interface FunctionalTesting {
  funcID: string
  funcName: string
  percentControl: string
}
```

### 3.9 国际化与TypeScript

#### 3.9.1 vue-i18n类型安全

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'

// 1. i18n钩子使用
const { t, locale } = useI18n()

// 2. 语言检测
const localLanguage = navigator.language.toLowerCase()
const isChineseLanguage = localLanguage === 'zh-cn' || localLanguage === 'zh-tw'
const isKhmerLanguage = localLanguage === 'km-kh'

// 3. 类型安全的翻译
type TranslationKey = 
  | 'common.save'
  | 'common.cancel'
  | 'error.networkError'
  | 'testing.selectPoint'

const getTranslation = (key: TranslationKey): string => {
  return t(key)
}
</script>
```

### 3.10 错误处理与类型安全

#### 3.10.1 自定义错误类型

```typescript
// 自定义错误类
class ApiError extends Error {
  constructor(
    public code: string,
    message: string,
    public statusCode?: number
  ) {
    super(message)
    this.name = 'ApiError'
  }
}

class ValidationError extends Error {
  constructor(
    message: string,
    public field: string
  ) {
    super(message)
    this.name = 'ValidationError'
  }
}

// 结果类型（类似Rust的Result）
type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E }

// 使用示例
const processUserData = (
  userData: unknown
): Result<User, ValidationError> => {
  try {
    if (!userData || typeof userData !== 'object') {
      return {
        success: false,
        error: new ValidationError('无效的用户数据', 'userData')
      }
    }
    
    const user = userData as User
    return { success: true, data: user }
  } catch (error) {
    return {
      success: false,
      error: error instanceof ValidationError 
        ? error 
        : new ValidationError('数据处理失败', 'unknown')
    }
  }
}
```

### 3.11 测试相关TypeScript

#### 3.11.1 测试接口定义

```typescript
// 测试相关类型
interface TestingItem {
  id: string
  nameTextId: string
  status?: number
  value?: string
  images?: string[]
}

interface MeasurementResult {
  nameTextId: string
  status: number
  value: string
  images: string[]
}

// Window接口扩展（与原生APP通信）
declare global {
  interface Window {
    DataFlowInterface?: {
      jsCallAndroidMethod: (method: string, params: string) => string
    }
    HVMeasureInterface?: {
      jsCallAndroidMethod: (method: string, params: string) => void
    }
  }
}

// 使用示例
const callNativeMethod = (method: string, data: any) => {
  if (window.DataFlowInterface) {
    return window.DataFlowInterface.jsCallAndroidMethod(
      method, 
      JSON.stringify(data)
    )
  }
  console.warn('原生接口不可用')
  return ''
}
```

## 4. 项目实践总结

### 4.1 TypeScript在Vue项目中的价值

1. **类型安全**：编译时捕获错误，减少运行时问题
2. **更好的IDE支持**：智能提示、自动完成、重构支持
3. **代码可维护性**：清晰的接口定义，便于团队协作
4. **文档价值**：类型定义即文档，减少额外文档工作量

### 4.2 常见问题与解决方案

#### 4.2.1 第三方库类型问题

```typescript
// 1. 使用@types包
npm install @types/d3 @types/lodash

// 2. 自定义模块声明
declare module 'some-library' {
  export function someFunction(param: string): void
}

// 3. 处理无类型定义的库
const library = require('some-old-library') as any
```

#### 4.2.2 性能优化相关TypeScript

```typescript
// 使用lodash的防抖函数
import { debounce } from 'lodash'

// 类型安全的防抖函数
type DebouncedFunction<T extends (...args: any[]) => any> = 
  T & { cancel(): void; flush(): ReturnType<T> }

const createDebouncedHandler = <T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): DebouncedFunction<T> => {
  return debounce(fn, delay)
}

// 使用示例
const handleSearch = createDebouncedHandler((query: string) => {
  console.log('搜索:', query)
}, 300)
```

这些知识点和实践经验基于实际项目应用，能帮助开发者在Vue 3 + TypeScript项目中写出更安全、更可维护的代码。掌握这些内容不仅对面试有帮助，更重要的是能在实际工作中提高开发效率和代码质量。