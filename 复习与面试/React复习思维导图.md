# React复习思维导图

## 🌟 React核心概念

### 1. 基础概念
```
React
├── 声明式编程
├── 组件化
├── 虚拟DOM
├── JSX语法
├── 单向数据流
└── 函数式编程理念
```

### 2. 组件系统
```
组件
├── 函数组件
│   ├── 纯函数组件
│   ├── Hook组件
│   └── 高阶组件(HOC)
├── 类组件
│   ├── 生命周期
│   ├── state管理
│   └── this绑定
└── 组件通信
    ├── props传递
    ├── 回调函数
    ├── Context API
    ├── Redux/Zustand
    └── 事件总线
```

### 3. 生命周期
```
生命周期
├── 挂载阶段
│   ├── constructor()
│   ├── componentDidMount()
│   └── render()
├── 更新阶段
│   ├── componentDidUpdate()
│   ├── getSnapshotBeforeUpdate()
│   └── shouldComponentUpdate()
├── 卸载阶段
│   └── componentWillUnmount()
└── 错误处理
    ├── componentDidCatch()
    └── static getDerivedStateFromError()
```

## 🎣 React Hooks

### 1. 基础Hooks
```
基础Hooks
├── useState
│   ├── 状态管理
│   ├── 函数式更新
│   └── 惰性初始状态
├── useEffect
│   ├── 副作用处理
│   ├── 依赖数组
│   ├── 清理函数
│   └── 模拟生命周期
└── useContext
    ├── 跨组件通信
    ├── 避免prop drilling
    └── Context.Provider
```

### 2. 高级Hooks
```
高级Hooks
├── useReducer
│   ├── 复杂状态逻辑
│   ├── reducer函数
│   └── dispatch机制
├── useMemo
│   ├── 计算结果缓存
│   ├── 性能优化
│   └── 依赖对比
├── useCallback
│   ├── 函数缓存
│   ├── 子组件优化
│   └── 依赖对比
├── useRef
│   ├── DOM引用
│   ├── 可变值存储
│   └── 不触发重渲染
├── useLayoutEffect
│   ├── 同步执行
│   ├── DOM变更前执行
│   └── 与useEffect区别
└── useImperativeHandle
    ├── 暴露子组件方法
    ├── 与forwardRef配合
    └── 命令式操作
```

### 3. 自定义Hooks
```
自定义Hooks
├── 逻辑复用
├── 状态逻辑抽离
├── 命名规范(use开头)
├── 常见场景
│   ├── useLocalStorage
│   ├── useFetch
│   ├── useDebounce
│   ├── useThrottle
│   └── useWindowSize
└── 最佳实践
    ├── 单一职责
    ├── 依赖最小化
    └── 返回对象/数组
```

## ⚡ 性能优化

### 1. 渲染优化
```
渲染优化
├── React.memo
│   ├── 浅比较props
│   ├── 自定义比较函数
│   └── 适用场景
├── PureComponent
│   ├── 类组件优化
│   ├── 自动浅比较
│   └── shouldComponentUpdate
├── useMemo
│   ├── 计算结果缓存
│   ├── 复杂计算优化
│   └── 对象/数组缓存
└── useCallback
    ├── 函数引用缓存
    ├── 子组件props优化
    └── 事件处理优化
```

### 2. 代码分割
```
代码分割
├── React.lazy
│   ├── 动态导入
│   ├── 组件懒加载
│   └── Suspense配合
├── Suspense
│   ├── 加载状态处理
│   ├── fallback组件
│   └── 错误边界
├── 路由级分割
│   ├── 页面懒加载
│   ├── Bundle分离
│   └── 首屏优化
└── 组件级分割
    ├── 按需加载
    ├── 条件渲染
    └── 第三方库分割
```

### 3. 虚拟化
```
虚拟化
├── 长列表优化
├── react-window
├── react-virtualized
├── 可见区域渲染
├── 滚动性能
└── 内存优化
```

## 🛠️ 状态管理

### 1. 内置状态管理
```
内置状态管理
├── useState
│   ├── 局部状态
│   ├── 简单场景
│   └── 状态提升
├── useReducer
│   ├── 复杂状态逻辑
│   ├── 状态集中管理
│   └── 可预测更新
├── useContext
│   ├── 全局状态
│   ├── 主题/语言
│   └── 用户信息
└── Context + Reducer
    ├── 中等复杂度应用
    ├── 模拟Redux模式
    └── 避免第三方依赖
```

### 2. 第三方状态管理
```
第三方状态管理
├── Redux
│   ├── 单一数据源
│   ├── Action/Reducer模式
│   ├── 中间件机制
│   ├── Redux Toolkit
│   └── react-redux
├── MobX
│   ├── 响应式编程
│   ├── 可观察状态
│   ├── 自动追踪依赖
│   └── 装饰器语法
├── Zustand
│   ├── 轻量级
│   ├── 简单API
│   ├── TypeScript友好
│   └── 无样板代码
├── Recoil
│   ├── Facebook官方
│   ├── 原子化状态
│   ├── 并发安全
│   └── 实验性
└── Jotai
    ├── 原子化状态
    ├── 自下而上
    ├── 灵活组合
    └── 最小重渲染
```

## 🌐 生态系统

### 1. 路由
```
路由
├── React Router
│   ├── BrowserRouter
│   ├── HashRouter
│   ├── Route/Routes
│   ├── Link/NavLink
│   ├── useNavigate
│   ├── useParams
│   ├── useLocation
│   └── 路由守卫
├── Next.js Router
│   ├── 文件系统路由
│   ├── 动态路由
│   ├── API路由
│   └── 中间件
└── Reach Router (已合并)
```

### 2. UI组件库
```
UI组件库
├── Ant Design
│   ├── 企业级UI
│   ├── 组件丰富
│   ├── 定制主题
│   └── TypeScript支持
├── Material-UI (MUI)
│   ├── Material Design
│   ├── 样式系统
│   ├── 主题定制
│   └── 响应式设计
├── Chakra UI
│   ├── 简洁易用
│   ├── 可访问性
│   ├── 样式props
│   └── 深色模式
├── React Bootstrap
│   ├── Bootstrap集成
│   ├── 响应式网格
│   ├── 组件化
│   └── 轻量级
└── 无头组件库
    ├── Headless UI
    ├── Radix UI
    ├── Reach UI
    └── Ariakit
```

### 3. 样式方案
```
样式方案
├── CSS-in-JS
│   ├── styled-components
│   ├── emotion
│   ├── JSS
│   └── Stitches
├── CSS Modules
│   ├── 局部作用域
│   ├── 类名哈希
│   ├── 编译时处理
│   └── 零运行时开销
├── Utility-First
│   ├── Tailwind CSS
│   ├── 原子化类名
│   ├── 响应式设计
│   └── JIT模式
└── 传统CSS
    ├── SCSS/SASS
    ├── Less
    ├── PostCSS
    └── CSS变量
```

### 4. 测试
```
测试
├── 单元测试
│   ├── Jest
│   ├── React Testing Library
│   ├── Enzyme (deprecated)
│   └── 快照测试
├── 集成测试
│   ├── 组件集成
│   ├── 用户交互
│   ├── 数据流测试
│   └── Mock策略
├── E2E测试
│   ├── Cypress
│   ├── Playwright
│   ├── Puppeteer
│   └── 自动化流程
└── 测试策略
    ├── 测试金字塔
    ├── TDD/BDD
    ├── 覆盖率
    └── 持续集成
```

## 🔧 工具链

### 1. 构建工具
```
构建工具
├── Create React App
│   ├── 零配置
│   ├── webpack封装
│   ├── 开发服务器
│   └── 生产构建
├── Vite
│   ├── 极速启动
│   ├── ES模块
│   ├── HMR
│   └── 插件生态
├── Next.js
│   ├── 全栈框架
│   ├── SSR/SSG
│   ├── API路由
│   └── 优化内置
├── Gatsby
│   ├── 静态站点
│   ├── GraphQL
│   ├── 插件系统
│   └── 性能优化
└── 自定义配置
    ├── webpack
    ├── Rollup
    ├── Parcel
    └── esbuild
```

### 2. 开发工具
```
开发工具
├── React Developer Tools
│   ├── 组件树
│   ├── Props/State查看
│   ├── 性能分析
│   └── Hook调试
├── 代码质量
│   ├── ESLint
│   ├── Prettier
│   ├── TypeScript
│   └── Husky
├── 调试工具
│   ├── Chrome DevTools
│   ├── React Profiler
│   ├── Why Did You Render
│   └── React Query DevTools
└── 性能监控
    ├── React DevTools Profiler
    ├── Lighthouse
    ├── Web Vitals
    └── Bundle Analyzer
```

## 🏗️ 架构模式

### 1. 组件架构
```
组件架构
├── 原子设计
│   ├── 原子(Atoms)
│   ├── 分子(Molecules)
│   ├── 生物(Organisms)
│   ├── 模板(Templates)
│   └── 页面(Pages)
├── 容器/展示组件
│   ├── Container Components
│   ├── Presentational Components
│   ├── 逻辑分离
│   └── 可测试性
├── 特性驱动
│   ├── 按功能组织
│   ├── 共享组件
│   ├── 独立部署
│   └── 团队协作
└── 分层架构
    ├── UI层
    ├── 业务逻辑层
    ├── 数据访问层
    └── 基础设施层
```

### 2. 数据流模式
```
数据流模式
├── 单向数据流
│   ├── 父→子传递
│   ├── 子→父回调
│   ├── 兄弟组件通信
│   └── 状态提升
├── Flux架构
│   ├── Action
│   ├── Dispatcher
│   ├── Store
│   └── View
├── Redux模式
│   ├── 单一数据源
│   ├── 状态只读
│   ├── 纯函数修改
│   └── 时间旅行
└── 响应式编程
    ├── Observer模式
    ├── 发布订阅
    ├── RxJS集成
    └── 数据流管道
```

## 🎯 最佳实践

### 1. 组件设计原则
```
组件设计原则
├── 单一职责
├── 可复用性
├── 可组合性
├── 可测试性
├── 可维护性
├── 性能考量
├── 可访问性
└── 类型安全
```

### 2. 代码组织
```
代码组织
├── 文件夹结构
│   ├── 按功能分组
│   ├── 按类型分组
│   ├── 混合方式
│   └── 单体仓库
├── 命名规范
│   ├── 组件命名
│   ├── 文件命名
│   ├── 变量命名
│   └── 常量命名
├── 导入/导出
│   ├── 默认导出
│   ├── 命名导出
│   ├── 重新导出
│   └── 动态导入
└── 文档注释
    ├── JSDoc
    ├── PropTypes
    ├── TypeScript
    └── Storybook
```

### 3. 性能优化策略
```
性能优化策略
├── 渲染优化
│   ├── 减少重渲染
│   ├── 合理使用memo
│   ├── 避免内联对象
│   └── key的正确使用
├── 状态管理优化
│   ├── 状态归一化
│   ├── 最小化状态
│   ├── 派生状态
│   └── 批量更新
├── 资源优化
│   ├── 图片懒加载
│   ├── 代码分割
│   ├── Tree Shaking
│   └── CDN使用
└── 用户体验
    ├── 骨架屏
    ├── 加载状态
    ├── 错误边界
    └── 无障碍访问
```

## 🚀 新特性与未来

### 1. React 18新特性
```
React 18新特性
├── 并发特性
│   ├── Concurrent Rendering
│   ├── Automatic Batching
│   ├── Transitions
│   └── Suspense改进
├── 新Hooks
│   ├── useId
│   ├── useDeferredValue
│   ├── useTransition
│   ├── useSyncExternalStore
│   └── useInsertionEffect
├── 严格模式
│   ├── 双重渲染
│   ├── Effect检查
│   ├── 废弃API警告
│   └── 内存泄漏检测
└── 服务端渲染
    ├── Streaming SSR
    ├── Selective Hydration
    ├── React Server Components
    └── 性能改进
```

### 2. 未来发展
```
未来发展
├── Server Components
├── Concurrent Features
├── 编译器优化
├── 更好的DevTools
├── Web标准集成
└── 跨平台能力
```

## 📚 学习路径

### 1. 初级阶段
```
初级阶段
├── JavaScript基础
├── ES6+语法
├── JSX语法
├── 组件基础
├── Props/State
├── 事件处理
├── 条件渲染
├── 列表渲染
└── 表单处理
```

### 2. 中级阶段
```
中级阶段
├── Hooks深入
├── 组件通信
├── 状态管理
├── 路由使用
├── HTTP请求
├── 性能优化
├── 错误处理
└── 测试基础
```

### 3. 高级阶段
```
高级阶段
├── 架构设计
├── 性能调优
├── 源码分析
├── 自定义Hooks
├── 工具链配置
├── SSR/SSG
├── 微前端
└── 最佳实践
```
