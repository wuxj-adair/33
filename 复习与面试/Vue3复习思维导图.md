# Vue3 复习思维导图

## 🎯 Vue3 核心概念
```
Vue3
├── 渐进式框架
│   ├── 声明式渲染
│   ├── 组件化
│   └── 响应式数据绑定
├── MVVM架构模式
│   ├── Model（数据层）
│   ├── View（视图层）
│   └── ViewModel（Vue实例）
└── 单文件组件(.vue)
    ├── <template>模板
    ├── <script>逻辑
    └── <style>样式
```

## ⚡ Composition API（核心特性）
```
Composition API
├── setup()函数
│   ├── 生命周期钩子的替代
│   ├── 返回响应式数据和方法
│   └── 接收props和context参数
├── 响应式API
│   ├── ref() - 基本类型响应式
│   ├── reactive() - 对象类型响应式
│   ├── computed() - 计算属性
│   └── watch/watchEffect() - 侦听器
├── 生命周期钩子
│   ├── onMounted()
│   ├── onUpdated()
│   ├── onUnmounted()
│   └── onBeforeMount()等
└── 逻辑复用
    ├── 自定义组合函数(Composables)
    ├── 更好的TypeScript支持
    └── 逻辑提取和重用
```

## 🔄 响应式系统
```
响应式系统
├── Proxy代理机制
│   ├── 替代Vue2的Object.defineProperty
│   ├── 支持数组索引和长度变化
│   └── 更好的性能表现
├── 响应式数据类型
│   ├── ref
│   │   ├── .value访问/修改
│   │   ├── 模板中自动解包
│   │   └── 响应式基本类型包装
│   ├── reactive
│   │   ├── 深度响应式对象
│   │   ├── 不能解构赋值
│   │   └── 保持引用响应式
│   └── toRef/toRefs
│       ├── 解构reactive对象
│       └── 保持响应式连接
├── 计算属性与侦听器
│   ├── computed() - 缓存计算结果
│   ├── watch() - 侦听特定数据源
│   └── watchEffect() - 自动侦听依赖
└── 响应式工具函数
    ├── unref() - 获取值
    ├── isRef() - 判断类型
    ├── isReactive() - 判断类型
    └── readonly() - 只读代理
```

## 🔄 生命周期
```
生命周期钩子
├── 创建阶段
│   ├── setup() - 替代beforeCreate/created
│   └── onBeforeMount()
├── 挂载阶段
│   ├── onMounted()
│   └── DOM元素可访问
├── 更新阶段
│   ├── onBeforeUpdate()
│   ├── onUpdated()
│   └── 数据变化触发重渲染
├── 卸载阶段
│   ├── onBeforeUnmount()
│   ├── onUnmounted()
│   └── 清理副作用
└── 错误处理
    ├── onErrorCaptured()
    └── 捕获子组件错误
```

## 🧩 组件系统
```
组件系统
├── 组件定义
│   ├── 单文件组件(.vue)
│   ├── 选项式API vs 组合式API
│   └── defineComponent()
├── 组件通信
│   ├── Props向下传递
│   │   ├── defineProps()
│   │   ├── 类型验证
│   │   └── 默认值
│   ├── Events向上传递
│   │   ├── defineEmits()
│   │   ├── $emit触发事件
│   │   └── 自定义事件
│   ├── 插槽(Slots)
│   │   ├── 默认插槽
│   │   ├── 具名插槽
│   │   └── 作用域插槽
│   └── 依赖注入
│       ├── provide/inject
│       └── 跨层级通信
├── 动态组件
│   ├── <component :is="componentName">
│   ├── keep-alive缓存
│   └── 异步组件
└── 组件高级特性
    ├── Teleport传送门
    ├── Suspense异步组件
    └── Fragment多根节点
```

## 📝 指令系统
```
指令系统
├── 内置指令
│   ├── v-model双向绑定
│   │   ├── 表单元素绑定
│   │   ├── 组件v-model
│   │   └── 自定义修饰符
│   ├── v-show/v-if条件渲染
│   ├── v-for列表渲染
│   │   ├── :key绑定
│   │   └── 数组/对象遍历
│   ├── v-on事件处理
│   │   ├── 事件修饰符
│   │   └── 按键修饰符
│   └── v-bind属性绑定
│       ├── 动态属性名
│       └── 修饰符.prop/.attr
└── 自定义指令
    ├── 指令钩子函数
    ├── 参数和修饰符
    └── 指令的生命周期
```

## 🚀 工具链与生态
```
工具链与生态
├── 构建工具
│   ├── Vite（推荐）
│   │   ├── 快速冷启动
│   │   ├── 热更新HMR
│   │   └── ES模块支持
│   └── Vue CLI
├── 开发工具
│   ├── Vue DevTools
│   ├── VSCode插件
│   │   ├── Vue Language Features
│   │   └── TypeScript支持
│   └── 代码格式化
├── 路由管理
│   ├── Vue Router 4
│   │   ├── 声明式/编程式导航
│   │   ├── 路由守卫
│   │   ├── 动态路由
│   │   └── 嵌套路由
│   └── 路由懒加载
├── 状态管理
│   ├── Pinia（推荐）
│   │   ├── 更简单的语法
│   │   ├── 更好的TypeScript支持
│   │   └── 模块化设计
│   └── Vuex 4
└── UI组件库
    ├── Element Plus
    ├── Ant Design Vue
    ├── Naive UI
    └── Quasar Framework
```

## 🎯 性能优化
```
性能优化
├── 编译时优化
│   ├── Tree-shaking
│   ├── 静态提升
│   └── 死代码消除
├── 运行时优化
│   ├── Proxy响应式
│   ├── 按需更新
│   └── 更小的bundle
├── 组件优化
│   ├── 异步组件
│   ├── keep-alive缓存
│   ├── v-memo缓存
│   └── 计算属性缓存
└── 代码分割
    ├── 路由懒加载
    ├── 动态导入
    └── Webpack分包
```

## 🔧 测试
```
测试
├── 单元测试
│   ├── Vue Test Utils
│   ├── Jest/Vitest
│   └── 组件测试
├── 端到端测试
│   ├── Cypress
│   ├── Playwright
│   └── 用户行为测试
└── 测试工具
    ├── 组件挂载
    ├── 事件触发
    └── 断言匹配
```

## 📚 学习路径建议
```
学习路径
├── 基础阶段
│   ├── JavaScript ES6+
│   ├── HTML/CSS基础
│   └── Vue3核心概念
├── 进阶阶段
│   ├── Composition API深入
│   ├── 组件化开发
│   └── 状态管理
├── 实战阶段
│   ├── 项目搭建
│   ├── 路由配置
│   └── 接口对接
└── 优化阶段
    ├── 性能优化
    ├── 工程化配置
    └── 部署上线
```
