# Vue复习思维导图

## 1. Vue核心概念
```
Vue框架
├── 核心特性
│   ├── 响应式数据绑定
│   ├── 组件化开发
│   ├── 虚拟DOM
│   └── 指令系统
├── 生命周期
│   ├── 创建阶段
│   │   ├── beforeCreate
│   │   └── created
│   ├── 挂载阶段
│   │   ├── beforeMount
│   │   └── mounted
│   ├── 更新阶段
│   │   ├── beforeUpdate
│   │   └── updated
│   └── 销毁阶段
│       ├── beforeDestroy/beforeUnmount
│       └── destroyed/unmounted
└── 实例属性和方法
    ├── data
    ├── methods
    ├── computed
    └── watch
```

## 2. Vue响应式原理
```
响应式原理
├── Vue2
│   ├── Object.defineProperty
│   ├── 依赖收集
│   ├── 发布订阅模式
│   └── 数组变异方法
├── Vue3
│   ├── Proxy代理
│   ├── Reflect反射
│   ├── 依赖追踪
│   └── 副作用函数
└── 响应式数据类型
    ├── ref
    ├── reactive
    ├── computed
    └── watchEffect
```

## 3. 组件通信
```
组件通信
├── 父子组件
│   ├── props（父→子）
│   ├── $emit（子→父）
│   ├── $parent/$children
│   └── ref引用
├── 兄弟组件
│   ├── EventBus
│   ├── 共同父组件
│   └── 状态管理
├── 跨级组件
│   ├── provide/inject
│   ├── $attrs/$listeners
│   └── vuex/pinia
└── 全局通信
    ├── Vuex
    ├── Pinia
    └── 全局事件总线
```

## 4. Vue指令系统
```
指令系统
├── 内置指令
│   ├── v-if/v-else/v-show
│   ├── v-for
│   ├── v-model
│   ├── v-bind
│   ├── v-on
│   └── v-slot
├── 自定义指令
│   ├── 全局指令
│   ├── 局部指令
│   └── 指令钩子
└── 指令修饰符
    ├── 事件修饰符
    ├── 按键修饰符
    └── 系统修饰符
```

## 5. Vue路由(Vue Router)
```
Vue Router
├── 路由基础
│   ├── 路由配置
│   ├── 路由参数
│   ├── 查询参数
│   └── 路由元信息
├── 导航
│   ├── 编程式导航
│   ├── 声明式导航
│   └── 导航守卫
├── 高级特性
│   ├── 路由懒加载
│   ├── 嵌套路由
│   ├── 命名路由
│   └── 重定向与别名
└── 导航守卫
    ├── 全局守卫
    ├── 路由独享守卫
    └── 组件内守卫
```

## 6. 状态管理
```
状态管理
├── Vuex
│   ├── State
│   ├── Getters
│   ├── Mutations
│   ├── Actions
│   └── Modules
├── Pinia
│   ├── Store定义
│   ├── State
│   ├── Getters
│   └── Actions
└── 状态管理模式
    ├── 单向数据流
    ├── 状态树
    └── 时间旅行调试
```

## 7. Vue3新特性
```
Vue3新特性
├── Composition API
│   ├── setup函数
│   ├── 响应式API
│   ├── 生命周期钩子
│   └── 依赖注入
├── 性能优化
│   ├── Tree Shaking
│   ├── Proxy响应式
│   ├── Fragment
│   └── Teleport
├── TypeScript支持
│   ├── 类型推断
│   ├── 类型检查
│   └── 开发体验
└── 其他特性
    ├── 多根节点组件
    ├── Suspense
    └── 自定义渲染器
```

## 8. 性能优化
```
性能优化
├── 代码层面
│   ├── v-if vs v-show
│   ├── 计算属性缓存
│   ├── 组件懒加载
│   └── 长列表优化
├── 构建优化
│   ├── Webpack配置
│   ├── 代码分割
│   ├── 压缩优化
│   └── CDN加速
├── 运行时优化
│   ├── 虚拟滚动
│   ├── 图片懒加载
│   ├── 防抖节流
│   └── 内存泄漏防护
└── 工具检测
    ├── Vue DevTools
    ├── 性能分析
    └── 打包分析
```

## 9. 工程化与生态
```
Vue生态
├── 开发工具
│   ├── Vue CLI
│   ├── Vite
│   ├── Vue DevTools
│   └── VSCode插件
├── UI组件库
│   ├── Element UI/Plus
│   ├── Ant Design Vue
│   ├── Vuetify
│   └── Quasar
├── 移动端
│   ├── Vant
│   ├── Cube UI
│   └── NutUI
└── 测试工具
    ├── Vue Test Utils
    ├── Jest
    └── Cypress
```

## 10. 最佳实践
```
最佳实践
├── 项目结构
│   ├── 目录规范
│   ├── 命名规范
│   └── 代码规范
├── 组件设计
│   ├── 单一职责
│   ├── 可复用性
│   ├── 可维护性
│   └── 性能考虑
├── 数据管理
│   ├── 数据流向
│   ├── 状态管理
│   └── 异步处理
└── 开发规范
    ├── ESLint配置
    ├── Prettier格式化
    ├── Git提交规范
    └── 代码审查
```
