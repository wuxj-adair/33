# Vue3 面试准备指南

## 📋 知识点逻辑链

### 1. 基础概念链
```
Vue3框架理解 → MVVM架构 → 渐进式框架特点 → 与Vue2的区别
```

### 2. 响应式系统链
```
Proxy机制 → ref/reactive → 响应式原理 → computed/watch → 依赖收集与派发更新
```

### 3. Composition API链
```
setup函数 → 组合式函数 → 逻辑复用 → 与Options API对比 → 最佳实践
```

### 4. 组件化链
```
组件定义 → 组件通信 → 生命周期 → 插槽 → 动态组件 → 高阶组件
```

### 5. 生态工具链
```
Vite构建 → Vue Router → Pinia状态管理 → 测试工具 → 部署优化
```

---

## ❓ 面试常考问答

### 🔵 基础概念类

**Q: Vue3相比Vue2有哪些重大改进？**
<details>
<summary>点击查看答案</summary>

**A:** 
1. **性能提升**
   - 更小的bundle size（tree-shaking友好）
   - 更快的渲染（编译时优化）
   - 内存使用减少

2. **Composition API**
   - 更好的逻辑复用
   - 更好的TypeScript支持
   - 更灵活的代码组织

3. **响应式系统升级**
   - 使用Proxy替代Object.defineProperty
   - 支持数组索引和新增属性的响应式
   - 性能更好，支持更多数据类型

4. **新特性**
   - Fragment（多根节点）
   - Teleport（传送门）
   - Suspense（异步组件）

5. **更好的Tree-shaking**
   - 按需引入，减少包体积
   - 编译时优化

</details>

---

**Q: 什么是MVVM架构？Vue是如何实现的？**
<details>
<summary>点击查看答案</summary>

**A:**
MVVM是Model-View-ViewModel的缩写：
- **Model**: 数据层，负责数据的获取和存储
- **View**: 视图层，负责页面展示
- **ViewModel**: 视图模型层，连接View和Model

**Vue的实现方式：**
1. **Model**: JavaScript对象作为数据源
2. **View**: 模板（template）作为视图
3. **ViewModel**: Vue实例作为连接层
   - 通过响应式系统监听数据变化
   - 通过模板编译将数据绑定到视图
   - 通过事件系统处理用户交互

**核心优势：**
- 数据驱动视图更新
- 双向数据绑定
- 声明式编程
- 职责分离明确

</details>

---

### 🔵 Composition API类

**Q: 详细解释setup函数的作用和执行时机？**
<details>
<summary>点击查看答案</summary>

**A:**
**setup函数作用：**
1. Composition API的入口函数
2. 替代Vue2的data、methods、computed等选项
3. 返回的数据和方法可在模板中使用

**执行时机：**
- 在组件实例创建之前执行
- 在beforeCreate和created生命周期之前
- 此时组件实例尚未创建，无法访问this

**参数说明：**
```javascript
setup(props, context) {
  // props: 响应式的组件props
  // context: { attrs, slots, emit, expose }
  
  return {
    // 返回的数据和方法可在模板中使用
  }
}
```

**注意事项：**
- setup内部不能使用this
- 需要手动引入生命周期钩子
- 返回的ref在模板中会自动解包

</details>

---

**Q: ref和reactive的区别及使用场景？**
<details>
<summary>点击查看答案</summary>

**A:**

| 特性 | ref | reactive |
|------|-----|----------|
| **适用类型** | 基本类型、对象类型 | 对象类型（Object、Array） |
| **访问方式** | .value | 直接访问 |
| **模板使用** | 自动解包，不需要.value | 直接使用 |
| **响应式原理** | 包装成RefImpl对象 | Proxy代理 |

**使用场景：**

```javascript
// ref - 基本类型
const count = ref(0)
const name = ref('张三')

// ref - 对象类型（也可以，内部会调用reactive）
const user = ref({ name: '李四', age: 20 })

// reactive - 对象类型
const state = reactive({
  count: 0,
  user: { name: '王五', age: 25 }
})

// 解构reactive对象需要使用toRefs
const { count, user } = toRefs(state)
```

**选择建议：**
- 基本类型用ref
- 对象类型推荐reactive
- 需要解构时用reactive + toRefs

</details>

---

**Q: computed和watch的区别？watchEffect又是什么？**
<details>
<summary>点击查看答案</summary>

**A:**

**computed（计算属性）：**
- 基于依赖进行缓存，依赖不变不重新计算
- 必须有返回值
- 用于处理复杂的逻辑计算
- 同步执行

```javascript
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})
```

**watch（侦听器）：**
- 侦听特定数据源的变化
- 可以执行副作用操作
- 可以访问新值和旧值
- 支持深度侦听和立即执行

```javascript
watch(count, (newVal, oldVal) => {
  console.log(`count从${oldVal}变为${newVal}`)
}, { immediate: true, deep: true })
```

**watchEffect：**
- 自动收集依赖
- 不能获取旧值
- 立即执行一次
- 适合副作用操作

```javascript
watchEffect(() => {
  console.log(`count的值是：${count.value}`)
  // 自动追踪count的变化
})
```

**使用建议：**
- 数据计算用computed
- 数据变化执行操作用watch
- 自动追踪依赖的副作用用watchEffect

</details>

---

### 🔵 响应式系统类

**Q: Vue3的响应式原理是什么？与Vue2有什么区别？**
<details>
<summary>点击查看答案</summary>

**A:**

**Vue3响应式原理（Proxy）：**
1. 使用Proxy对象拦截属性访问
2. get时收集依赖（track）
3. set时触发更新（trigger）
4. 支持所有操作类型（增删改查）

**Vue2响应式原理（Object.defineProperty）：**
1. 遍历对象属性定义getter/setter
2. 只能监听已存在的属性
3. 数组需要特殊处理
4. 新增属性需要Vue.set()

**Proxy优势：**
```javascript
// Vue3 - Proxy
const data = reactive({
  count: 0,
  list: [1, 2, 3]
})

// 支持所有操作
data.count++              // ✅ 响应式
data.newProp = 'new'      // ✅ 响应式
data.list[0] = 10         // ✅ 响应式
data.list.push(4)         // ✅ 响应式

// Vue2 - Object.defineProperty
data.newProp = 'new'      // ❌ 不响应式，需要Vue.set
data.list[0] = 10         // ❌ 不响应式
```

**性能对比：**
- Proxy只在访问时代理，性能更好
- 支持更多数据类型（Map、Set、WeakMap、WeakSet）
- 更好的内存管理

</details>

---

### 🔵 组件通信类

**Q: Vue3中组件通信的方式有哪些？**
<details>
<summary>点击查看答案</summary>

**A:**

**1. Props（父→子）**
```javascript
// 子组件
const props = defineProps({
  title: String,
  count: { type: Number, default: 0 }
})
```

**2. Emits（子→父）**
```javascript
// 子组件
const emit = defineEmits(['update', 'delete'])
emit('update', newValue)

// 父组件
<Child @update="handleUpdate" />
```

**3. v-model（双向绑定）**
```javascript
// 子组件
const props = defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])

// 父组件
<Child v-model="value" />
```

**4. 插槽（内容分发）**
```vue
<!-- 父组件 -->
<Child>
  <template #header>头部内容</template>
  <template #default="{ user }">{{ user.name }}</template>
</Child>

<!-- 子组件 -->
<slot name="header"></slot>
<slot :user="user"></slot>
```

**5. Provide/Inject（跨层级）**
```javascript
// 祖先组件
provide('theme', 'dark')

// 后代组件
const theme = inject('theme', 'light') // 默认值
```

**6. 全局状态管理（Pinia/Vuex）**
```javascript
// store
export const useCountStore = defineStore('count', () => {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
})

// 组件中使用
const store = useCountStore()
```

</details>

---

### 🔵 生命周期类

**Q: Vue3的生命周期钩子有哪些？与Vue2有什么变化？**
<details>
<summary>点击查看答案</summary>

**A:**

**Vue3生命周期对比：**

| Vue2 | Vue3 Options API | Vue3 Composition API |
|------|------------------|---------------------|
| beforeCreate | beforeCreate | setup() |
| created | created | setup() |
| beforeMount | beforeMount | onBeforeMount |
| mounted | mounted | onMounted |
| beforeUpdate | beforeUpdate | onBeforeUpdate |
| updated | updated | onUpdated |
| beforeDestroy | beforeUnmount | onBeforeUnmount |
| destroyed | unmounted | onUnmounted |

**Composition API使用示例：**
```javascript
import { onMounted, onBeforeUnmount } from 'vue'

setup() {
  onMounted(() => {
    console.log('组件已挂载')
    // 初始化操作
  })
  
  onBeforeUnmount(() => {
    console.log('组件即将卸载')
    // 清理操作
  })
}
```

**主要变化：**
1. `setup()`替代了`beforeCreate`和`created`
2. 销毁相关钩子改名（destroy → unmount）
3. Composition API中需要显式导入
4. 可以多次调用同一个钩子

</details>

---

### 🔵 路由和状态管理类

**Q: Pinia相比Vuex有什么优势？**
<details>
<summary>点击查看答案</summary>

**A:**

**Pinia优势：**

**1. 更简单的语法**
```javascript
// Pinia
export const useCountStore = defineStore('count', () => {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
})

// Vuex
const store = new Vuex.Store({
  state: { count: 0 },
  mutations: {
    increment(state) { state.count++ }
  },
  actions: {
    increment(context) { context.commit('increment') }
  }
})
```

**2. 更好的TypeScript支持**
- 自动类型推断
- 不需要复杂的类型定义

**3. 模块化设计**
- 每个store都是独立的
- 无需命名空间
- 支持自动按需导入

**4. 开发体验更好**
- 支持热更新
- 更好的DevTools支持
- 支持插件系统

**5. 更好的Tree-shaking**
- 只打包使用的store
- 减少bundle体积

**使用对比：**
```javascript
// 组件中使用Pinia
const countStore = useCountStore()
countStore.increment() // 直接调用

// 组件中使用Vuex
this.$store.commit('increment') // 需要commit
```

</details>

---

### 🔵 性能优化类

**Q: Vue3有哪些性能优化手段？**
<details>
<summary>点击查看答案</summary>

**A:**

**1. 编译时优化**
- **静态提升**: 静态节点提升到render函数外部
- **靶向更新**: 只更新动态内容
- **Tree-shaking**: 删除未使用的代码

**2. 运行时优化**
```javascript
// v-memo - 缓存子树
<div v-memo="[valueA, valueB]">
  <!-- 只有valueA或valueB变化时才重新渲染 -->
</div>

// 异步组件 - 懒加载
const AsyncComp = defineAsyncComponent(() => 
  import('./components/Heavy.vue')
)
```

**3. 组件优化**
```javascript
// keep-alive - 缓存组件
<keep-alive>
  <component :is="currentComponent" />
</keep-alive>

// 计算属性缓存
const expensiveValue = computed(() => {
  // 复杂计算，会被缓存
  return heavyCalculation(data.value)
})
```

**4. 列表优化**
```vue
<!-- 使用key优化列表渲染 -->
<div v-for="item in items" :key="item.id">
  {{ item.name }}
</div>

<!-- 虚拟列表处理大数据 -->
<VirtualList :items="largeList" :item-size="50" />
```

**5. 代码分割**
```javascript
// 路由懒加载
const routes = [
  {
    path: '/about',
    component: () => import('../views/About.vue')
  }
]

// 动态导入
const loadModule = () => import('./utils/helper')
```

</details>

---

### 🔵 工程化类

**Q: Vite相比Webpack有什么优势？**
<details>
<summary>点击查看答案</summary>

**A:**

**Vite优势：**

**1. 开发体验**
- **极快的冷启动**: 无需打包，直接启动服务器
- **即时热更新**: 基于ESM的HMR，更新速度快
- **按需编译**: 只编译当前页面需要的模块

**2. 现代化特性**
- **原生ESM支持**: 开发时使用原生ES模块
- **内置优化**: 预构建依赖，优化加载性能
- **多框架支持**: Vue、React、Svelte等

**3. 构建性能**
```bash
# Webpack (传统)
启动时间: 30-60秒
热更新: 1-3秒

# Vite
启动时间: 1-3秒
热更新: 100-300ms
```

**4. 配置简化**
```javascript
// vite.config.js - 简洁配置
export default {
  plugins: [vue()],
  build: {
    outDir: 'dist'
  }
}

// webpack.config.js - 复杂配置
module.exports = {
  entry: './src/main.js',
  module: { rules: [/* 各种loader配置 */] },
  plugins: [/* 各种plugin配置 */]
}
```

**5. 生产构建**
- 使用Rollup打包，产物更优化
- 更好的Tree-shaking效果
- 支持多种构建目标

</details>

---

## 🎯 面试技巧

### 回答结构建议
1. **先答要点** - 简明扼要说出核心内容
2. **展开细节** - 详细说明实现原理或使用方法
3. **举例说明** - 提供具体的代码示例
4. **对比优势** - 与其他方案对比，突出优势
5. **实际应用** - 结合项目经验说明使用场景

### 常见追问准备
- "你在项目中是如何使用的？"
- "遇到过什么问题，如何解决的？"
- "为什么选择这种方案？"
- "有没有更好的替代方案？"

### 加分项
- 关注Vue3最新特性和RFC
- 了解Vue生态工具链
- 有实际项目经验
- 能够深入讲解原理
- 对性能优化有思考

---

## 📚 推荐学习资源

- **官方文档**: [vuejs.org](https://vuejs.org)
- **Vue Mastery**: 在线学习平台
- **Vue School**: 专业Vue培训
- **GitHub**: Vue3源码学习
- **掘金/思否**: 技术文章和经验分享

祝你面试成功！🚀
