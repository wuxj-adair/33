# Vue3 组件系统面试代码示例大全

## 1. 组件注册

### 全局注册
```javascript
// main.js
import { createApp } from 'vue'
import MyButton from './components/MyButton.vue'

const app = createApp(App)

// 全局注册
app.component('MyButton', MyButton)
app.mount('#app')
```

### 局部注册
```vue
<!-- ParentComponent.vue -->
<template>
  <div>
    <MyButton>点击我</MyButton>
    <UserCard :user="user" />
  </div>
</template>

<script setup>
// 局部注册 - Composition API
import MyButton from './MyButton.vue'
import UserCard from './UserCard.vue'

const user = { name: '张三', age: 25 }
</script>
```

**面试重点**：全局注册会增加打包体积，局部注册支持tree-shaking

---

## 2. Props 属性传递

### 基础用法
```vue
<!-- 子组件 UserCard.vue -->
<template>
  <div class="user-card">
    <h3>{{ user.name }}</h3>
    <p>年龄: {{ user.age }}</p>
    <p>状态: {{ status }}</p>
    <p>积分: {{ computedScore }}</p>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Props定义
const props = defineProps({
  user: {
    type: Object,
    required: true
  },
  status: {
    type: String,
    default: 'active',
    validator: (value) => ['active', 'inactive', 'pending'].includes(value)
  },
  score: Number
})

// 使用计算属性处理props
const computedScore = computed(() => {
  return props.score ? props.score * 2 : 0
})
</script>
```

### TypeScript 支持
```vue
<script setup lang="ts">
interface User {
  name: string
  age: number
  email?: string
}

interface Props {
  user: User
  status?: 'active' | 'inactive' | 'pending'
  score?: number
}

const props = withDefaults(defineProps<Props>(), {
  status: 'active',
  score: 0
})
</script>
```

**面试重点**：单向数据流、Props验证、TypeScript支持

---

## 3. 组件事件

### 基础事件
```vue
<!-- 子组件 Counter.vue -->
<template>
  <div>
    <p>计数: {{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="decrement">-1</button>
    <button @click="reset">重置</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

// 定义可触发的事件
const emit = defineEmits(['update', 'reset', 'change'])

const increment = () => {
  count.value++
  emit('update', count.value)
  emit('change', { type: 'increment', value: count.value })
}

const decrement = () => {
  count.value--
  emit('update', count.value)  
  emit('change', { type: 'decrement', value: count.value })
}

const reset = () => {
  count.value = 0
  emit('reset')
  emit('update', count.value)
}
</script>
```

### 父组件监听事件
```vue
<!-- 父组件 -->
<template>
  <div>
    <h2>当前值: {{ currentValue }}</h2>
    <Counter 
      @update="handleUpdate"
      @reset="handleReset" 
      @change="handleChange"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Counter from './Counter.vue'

const currentValue = ref(0)

const handleUpdate = (value) => {
  currentValue.value = value
  console.log('更新值:', value)
}

const handleReset = () => {
  currentValue.value = 0
  console.log('已重置')
}

const handleChange = (event) => {
  console.log('变化类型:', event.type, '新值:', event.value)
}
</script>
```

**面试重点**：事件向上传递、参数传递、事件命名规范

---

## 4. 组件 v-model

### 单个 v-model
```vue
<!-- CustomInput.vue -->
<template>
  <input 
    :value="modelValue"
    @input="updateValue"
    :placeholder="placeholder"
  />
</template>

<script setup>
const props = defineProps({
  modelValue: String,
  placeholder: String
})

const emit = defineEmits(['update:modelValue'])

const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}
</script>
```

### 多个 v-model
```vue
<!-- UserForm.vue -->
<template>
  <div>
    <input 
      :value="firstName"
      @input="updateFirstName"
      placeholder="名"
    />
    <input 
      :value="lastName" 
      @input="updateLastName"
      placeholder="姓"
    />
  </div>
</template>

<script setup>
const props = defineProps({
  firstName: String,
  lastName: String
})

const emit = defineEmits(['update:firstName', 'update:lastName'])

const updateFirstName = (event) => {
  emit('update:firstName', event.target.value)
}

const updateLastName = (event) => {
  emit('update:lastName', event.target.value)
}
</script>
```

### 使用示例
```vue
<!-- 父组件使用 -->
<template>
  <div>
    <!-- 单个v-model -->
    <CustomInput v-model="message" placeholder="输入消息" />
    <p>输入的内容: {{ message }}</p>
    
    <!-- 多个v-model -->
    <UserForm 
      v-model:firstName="user.firstName" 
      v-model:lastName="user.lastName"
    />
    <p>用户姓名: {{ user.firstName }} {{ user.lastName }}</p>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

const message = ref('')
const user = reactive({
  firstName: '',
  lastName: ''
})
</script>
```

**面试重点**：v-model是语法糖、支持多个v-model、自定义修饰符

---

## 5. 透传 Attributes

### 基础透传
```vue
<!-- BaseButton.vue -->
<template>
  <!-- 属性会自动透传到根元素 -->
  <button class="base-button" v-bind="$attrs">
    <slot></slot>
  </button>
</template>

<script setup>
// 禁用自动透传（可选）
// defineOptions({
//   inheritAttrs: false
// })
</script>

<style>
.base-button {
  padding: 8px 16px;
  border-radius: 4px;
  border: 1px solid #ddd;
}
</style>
```

### 手动控制透传
```vue
<!-- WrappedInput.vue -->
<template>
  <div class="input-wrapper">
    <label v-if="label">{{ label }}</label>
    <!-- 手动将$attrs绑定到input元素 -->
    <input v-bind="$attrs" @input="$emit('update:modelValue', $event.target.value)" />
    <span v-if="error" class="error">{{ error }}</span>
  </div>
</template>

<script setup>
defineOptions({
  inheritAttrs: false // 禁用自动继承
})

const props = defineProps({
  label: String,
  error: String,
  modelValue: String
})

defineEmits(['update:modelValue'])
</script>
```

### 使用示例
```vue
<template>
  <div>
    <!-- 透传HTML属性 -->
    <BaseButton 
      type="submit" 
      disabled 
      data-test="submit-btn"
      @click="handleSubmit"
    >
      提交
    </BaseButton>
    
    <!-- 透传到指定元素 -->
    <WrappedInput
      v-model="email"
      type="email"
      placeholder="请输入邮箱"
      required
      label="邮箱地址"
      :error="emailError"
    />
  </div>
</template>
```

**面试重点**：自动透传机制、inheritAttrs控制、$attrs对象

---

## 6. 插槽（Slots）

### 默认插槽
```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <slot></slot>
  </div>
</template>
```

### 具名插槽
```vue
<!-- Layout.vue -->
<template>
  <div class="layout">
    <header>
      <slot name="header"></slot>
    </header>
    <main>
      <slot></slot> <!-- 默认插槽 -->
    </main>
    <footer>
      <slot name="footer"></slot>
    </footer>
  </div>
</template>
```

### 作用域插槽
```vue
<!-- DataList.vue -->
<template>
  <div class="data-list">
    <div 
      v-for="item in items" 
      :key="item.id"
      class="list-item"
    >
      <!-- 向插槽传递数据 -->
      <slot 
        :item="item" 
        :index="item.id"
        :isEven="item.id % 2 === 0"
      >
        <!-- 默认内容 -->
        <span>{{ item.name }}</span>
      </slot>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  items: Array
})
</script>
```

### 使用示例
```vue
<template>
  <div>
    <!-- 默认插槽 -->
    <Card>
      <h3>卡片标题</h3>
      <p>卡片内容</p>
    </Card>
    
    <!-- 具名插槽 -->
    <Layout>
      <template #header>
        <h1>网站标题</h1>
      </template>
      
      <p>主要内容区域</p>
      
      <template #footer>
        <p>版权信息</p>
      </template>
    </Layout>
    
    <!-- 作用域插槽 -->
    <DataList :items="users">
      <template #default="{ item, index, isEven }">
        <div :class="{ 'even-row': isEven }">
          <strong>{{ item.name }}</strong>
          <span>{{ item.age }}岁</span>
          <em>第{{ index }}项</em>
        </div>
      </template>
    </DataList>
  </div>
</template>

<script setup>
const users = [
  { id: 1, name: '张三', age: 25 },
  { id: 2, name: '李四', age: 30 },
  { id: 3, name: '王五', age: 28 }
]
</script>
```

**面试重点**：内容分发机制、作用域插槽的数据传递、插槽的降级处理

---

## 7. 依赖注入（Provide/Inject）

### 祖先组件提供数据
```vue
<!-- App.vue -->
<template>
  <div id="app">
    <h1>主应用</h1>
    <UserDashboard />
    <button @click="toggleTheme">切换主题</button>
    <button @click="updateUser">更新用户</button>
  </div>
</template>

<script setup>
import { provide, ref, reactive, readonly } from 'vue'
import UserDashboard from './UserDashboard.vue'

// 提供响应式数据
const theme = ref('light')
const user = reactive({
  name: '张三',
  role: 'admin',
  permissions: ['read', 'write', 'delete']
})

// 提供方法
const updateUser = () => {
  user.name = '李四'
  user.role = 'user'
}

const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}

// 提供数据和方法
provide('theme', readonly(theme))
provide('user', readonly(user))
provide('updateUser', updateUser)
provide('toggleTheme', toggleTheme)

// 也可以提供常量
provide('apiUrl', 'https://api.example.com')
</script>
```

### 后代组件注入数据
```vue
<!-- UserProfile.vue (深层嵌套组件) -->
<template>
  <div :class="[`theme-${theme}`, 'user-profile']">
    <h3>用户资料</h3>
    <p>姓名: {{ user.name }}</p>
    <p>角色: {{ user.role }}</p>
    <p>权限: {{ user.permissions.join(', ') }}</p>
    <button @click="updateUser">更新用户</button>
    <button @click="toggleTheme">切换主题</button>
    <p>API地址: {{ apiUrl }}</p>
  </div>
</template>

<script setup>
import { inject } from 'vue'

// 注入数据
const theme = inject('theme')
const user = inject('user')
const apiUrl = inject('apiUrl')

// 注入方法
const updateUser = inject('updateUser')
const toggleTheme = inject('toggleTheme')

// 提供默认值
const optionalData = inject('optional', '默认值')
</script>
```

### TypeScript 支持
```vue
<script setup lang="ts">
import { provide, inject, InjectionKey, Ref } from 'vue'

// 定义注入的类型
interface User {
  name: string
  role: string
  permissions: string[]
}

// 创建注入键
const userKey: InjectionKey<User> = Symbol('user')
const themeKey: InjectionKey<Ref<string>> = Symbol('theme')

// 提供时使用类型
provide(userKey, user)
provide(themeKey, theme)

// 注入时获得类型安全
const injectedUser = inject(userKey)
const injectedTheme = inject(themeKey)
</script>
```

**面试重点**：跨层级通信、避免props drilling、响应式注入、使用场景

---

## 8. 异步组件

### 基础异步组件
```javascript
import { defineAsyncComponent } from 'vue'

// 简单的异步组件
const AsyncChart = defineAsyncComponent(() => 
  import('./components/Chart.vue')
)

// 带选项的异步组件
const AsyncDataTable = defineAsyncComponent({
  loader: () => import('./components/DataTable.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorMessage,
  delay: 200, // 200ms后显示loading组件
  timeout: 3000, // 3秒后超时
  suspensible: false
})
```

### 在组件中使用
```vue
<template>
  <div>
    <h2>数据展示</h2>
    
    <!-- 异步组件 -->
    <Suspense>
      <template #default>
        <AsyncChart :data="chartData" />
      </template>
      <template #fallback>
        <div>图表加载中...</div>
      </template>
    </Suspense>
    
    <!-- 带错误处理的异步组件 -->
    <AsyncDataTable 
      :columns="columns" 
      :data="tableData" 
    />
  </div>
</template>

<script setup>
import { ref, defineAsyncComponent } from 'vue'

// 定义异步组件
const AsyncChart = defineAsyncComponent(() => 
  import('./Chart.vue')
)

const AsyncDataTable = defineAsyncComponent({
  loader: () => import('./DataTable.vue'),
  loadingComponent: () => import('./LoadingSpinner.vue'),
  errorComponent: () => import('./ErrorMessage.vue'),
  delay: 200,
  timeout: 3000
})

const chartData = ref([])
const tableData = ref([])
const columns = ref([])
</script>
```

### 条件加载异步组件
```vue
<template>
  <div>
    <button @click="showEditor = !showEditor">
      {{ showEditor ? '隐藏' : '显示' }}编辑器
    </button>
    
    <!-- 只有需要时才加载富文本编辑器 -->
    <div v-if="showEditor">
      <AsyncEditor v-model="content" />
    </div>
  </div>
</template>

<script setup>
import { ref, defineAsyncComponent } from 'vue'

const showEditor = ref(false)
const content = ref('')

// 富文本编辑器只在需要时加载
const AsyncEditor = defineAsyncComponent(() => 
  import('./RichTextEditor.vue')
)
</script>
```

**面试重点**：代码分割、懒加载、性能优化、Suspense边界

---

## 9. 动态组件

### 基础动态组件
```vue
<template>
  <div>
    <div class="tabs">
      <button 
        v-for="tab in tabs"
        :key="tab.name"
        @click="currentTab = tab.name"
        :class="{ active: currentTab === tab.name }"
      >
        {{ tab.label }}
      </button>
    </div>
    
    <!-- 动态组件 -->
    <component 
      :is="currentComponent"
      v-bind="currentProps"
      @update="handleUpdate"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import UserProfile from './UserProfile.vue'
import UserSettings from './UserSettings.vue'  
import UserPosts from './UserPosts.vue'

const currentTab = ref('profile')

const tabs = [
  { name: 'profile', label: '个人资料', component: UserProfile },
  { name: 'settings', label: '设置', component: UserSettings },
  { name: 'posts', label: '文章', component: UserPosts }
]

// 当前组件
const currentComponent = computed(() => {
  return tabs.find(tab => tab.name === currentTab.value)?.component
})

// 动态props
const currentProps = computed(() => {
  const props = { userId: 123 }
  
  if (currentTab.value === 'posts') {
    props.showDrafts = true
  }
  
  return props
})

const handleUpdate = (data) => {
  console.log('组件更新:', data)
}
</script>
```

### 表单字段动态渲染
```vue
<template>
  <form @submit.prevent="handleSubmit">
    <div 
      v-for="field in formFields" 
      :key="field.name"
      class="form-field"
    >
      <label>{{ field.label }}</label>
      
      <!-- 根据字段类型动态渲染不同组件 -->
      <component
        :is="getFieldComponent(field.type)"
        v-model="formData[field.name]"
        v-bind="field.props"
      />
    </div>
    
    <button type="submit">提交</button>
  </form>
</template>

<script setup>
import { ref, reactive } from 'vue'
import TextInput from './form/TextInput.vue'
import SelectInput from './form/SelectInput.vue'
import DatePicker from './form/DatePicker.vue'
import FileUpload from './form/FileUpload.vue'

const formData = reactive({})

const formFields = ref([
  {
    name: 'name',
    type: 'text',
    label: '姓名',
    props: { placeholder: '请输入姓名' }
  },
  {
    name: 'gender',
    type: 'select', 
    label: '性别',
    props: { 
      options: [
        { value: 'male', label: '男' },
        { value: 'female', label: '女' }
      ]
    }
  },
  {
    name: 'birthday',
    type: 'date',
    label: '生日',
    props: { format: 'YYYY-MM-DD' }
  },
  {
    name: 'avatar',
    type: 'file',
    label: '头像',
    props: { accept: 'image/*' }
  }
])

// 组件映射
const componentMap = {
  text: TextInput,
  select: SelectInput,
  date: DatePicker,
  file: FileUpload
}

const getFieldComponent = (type) => {
  return componentMap[type] || TextInput
}

const handleSubmit = () => {
  console.log('表单数据:', formData)
}
</script>
```

**面试重点**：运行时组件切换、组件映射、动态props传递

---

## 10. KeepAlive

### 基础缓存
```vue
<template>
  <div>
    <div class="tabs">
      <button 
        v-for="tab in tabs"
        :key="tab"
        @click="currentTab = tab"
        :class="{ active: currentTab === tab }"
      >
        {{ tab }}
      </button>
    </div>
    
    <!-- 缓存动态组件 -->
    <KeepAlive>
      <component :is="currentComponent" />
    </KeepAlive>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import TabA from './TabA.vue'
import TabB from './TabB.vue'
import TabC from './TabC.vue'

const currentTab = ref('TabA')
const tabs = ['TabA', 'TabB', 'TabC']

const componentMap = { TabA, TabB, TabC }

const currentComponent = computed(() => {
  return componentMap[currentTab.value]
})
</script>
```

### 选择性缓存
```vue
<template>
  <div>
    <div class="controls">
      <button @click="currentView = 'list'">列表</button>
      <button @click="currentView = 'detail'">详情</button>
      <button @click="currentView = 'edit'">编辑</button>
    </div>
    
    <!-- 只缓存列表和详情，不缓存编辑页面 -->
    <KeepAlive :include="['ListView', 'DetailView']">
      <component :is="currentComponent" :key="componentKey" />
    </KeepAlive>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ListView from './ListView.vue'
import DetailView from './DetailView.vue'  
import EditView from './EditView.vue'

const currentView = ref('list')

const componentMap = {
  list: ListView,
  detail: DetailView,
  edit: EditView
}

const currentComponent = computed(() => {
  return componentMap[currentView.value]
})

// 用于强制重新渲染编辑页面
const componentKey = computed(() => {
  return currentView.value === 'edit' ? Date.now() : currentView.value
})
</script>
```

### 缓存管理
```vue
<template>
  <div>
    <div class="tabs">
      <div 
        v-for="tab in openTabs" 
        :key="tab.id"
        class="tab"
        :class="{ active: currentTabId === tab.id }"
      >
        <span @click="switchTab(tab.id)">{{ tab.title }}</span>
        <button @click="closeTab(tab.id)">×</button>
      </div>
    </div>
    
    <!-- 限制缓存数量，超出时使用LRU策略 -->
    <KeepAlive :max="5" :include="cachedComponents">
      <component 
        :is="currentTab?.component" 
        :key="currentTabId"
        v-bind="currentTab?.props"
      />
    </KeepAlive>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const currentTabId = ref(1)
const openTabs = ref([
  { 
    id: 1, 
    title: '用户管理', 
    component: 'UserManagement',
    props: { department: 'IT' }
  },
  { 
    id: 2, 
    title: '订单列表', 
    component: 'OrderList',
    props: { status: 'pending' }
  }
])

const currentTab = computed(() => {
  return openTabs.value.find(tab => tab.id === currentTabId.value)
})

const cachedComponents = computed(() => {
  return openTabs.value.map(tab => tab.component)
})

const switchTab = (tabId) => {
  currentTabId.value = tabId
}

const closeTab = (tabId) => {
  const index = openTabs.value.findIndex(tab => tab.id === tabId)
  if (index > -1) {
    openTabs.value.splice(index, 1)
    
    // 如果关闭的是当前标签，切换到其他标签
    if (currentTabId.value === tabId && openTabs.value.length > 0) {
      currentTabId.value = openTabs.value[Math.min(index, openTabs.value.length - 1)].id
    }
  }
}
</script>
```

### 缓存组件生命周期
```vue
<!-- CachedComponent.vue -->
<template>
  <div>
    <h3>缓存组件</h3>
    <p>创建时间: {{ createdAt }}</p>
    <p>激活次数: {{ activatedCount }}</p>
    <input v-model="inputValue" placeholder="输入一些内容..." />
  </div>
</template>

<script setup>
import { ref, onMounted, onActivated, onDeactivated } from 'vue'

const createdAt = ref('')
const activatedCount = ref(0)
const inputValue = ref('')

onMounted(() => {
  createdAt.value = new Date().toLocaleTimeString()
  console.log('组件已挂载')
})

// 组件被激活时调用（从缓存中恢复）
onActivated(() => {
  activatedCount.value++
  console.log('组件已激活', activatedCount.value)
})

// 组件被停用时调用（被缓存）
onDeactivated(() => {
  console.log('组件已停用，状态已保存')
})
</script>
```

**面试重点**：组件缓存、LRU策略、include/exclude/max配置、activated/deactivated生命周期

---

## 11. 组件生命周期钩子

### Composition API 生命周期
```vue
<template>
  <div ref="containerRef">
    <h3>生命周期演示</h3>
    <p>计数: {{ count }}</p>
    <button @click="count++">增加</button>
  </div>
</template>

<script setup>
import { 
  ref, 
  onBeforeMount, 
  onMounted, 
  onBeforeUpdate, 
  onUpdated,
  onBeforeUnmount, 
  onUnmounted,
  onErrorCaptured,
  onRenderTracked,
  onRenderTriggered
} from 'vue'

const count = ref(0)
const containerRef = ref(null)

console.log('setup执行 - 相当于beforeCreate + created')

onBeforeMount(() => {
  console.log('onBeforeMount: DOM挂载前')
})

onMounted(() => {
  console.log('onMounted: DOM已挂载')
  console.log('DOM元素:', containerRef.value)
  
  // 在这里进行DOM操作、事件监听、数据获取
  document.addEventListener('click', handleDocumentClick)
})

onBeforeUpdate(() => {
  console.log('onBeforeUpdate: DOM更新前')
})

onUpdated(() => {
  console.log('onUpdated: DOM已更新')
  console.log('更新后的DOM:', containerRef.value)
})

onBeforeUnmount(() => {
  console.log('onBeforeUnmount: 组件卸载前')
  
  // 清理工作
  document.removeEventListener('click', handleDocumentClick)
})

onUnmounted(() => {
  console.log('onUnmounted: 组件已卸载')
})

// 错误捕获
onErrorCaptured((err, instance, info) => {
  console.error('捕获到错误:', err)
  console.log('错误组件:', instance)
  console.log('错误信息:', info)
  return false // 阻止错误继续传播
})

// 开发时调试用
onRenderTracked((event) => {
  console.log('依赖追踪:', event)
})

onRenderTriggered((event) => {
  console.log('依赖触发:', event)
})

const handleDocumentClick = () => {
  console.log('文档被点击')
}
</script>
```

### 实际应用场景
```vue
<template>
  <div>
    <div v-if="loading">加载中...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else>
      <h3>用户列表</h3>
      <ul>
        <li v-for="user in users" :key="user.id">
          {{ user.name }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, onErrorCaptured } from 'vue'

const users = ref([])
const loading = ref(true)
const error = ref(null)
let intervalId = null

onMounted(async () => {
  try {
    await fetchUsers()
    // 定时刷新数据
    intervalId = setInterval(fetchUsers, 30000)
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})

onBeforeUnmount(() => {
  // 清理定时器
  if (intervalId) {
    clearInterval(intervalId)
  }
})

onErrorCaptured((err) => {
  error.value = '发生了错误: ' + err.message
  loading.value = false
  return false
})

const fetchUsers = async () => {
  const response = await fetch('/api/users')
  if (!response.ok) {
    throw new Error('获取用户失败')
  }
  users.value = await response.json()
}
</script>
```

### Options API 对比
```vue
<script>
export default {
  data() {
    return {
      count: 0,
      timer: null
    }
  },
  
  beforeCreate() {
    console.log('beforeCreate: 实例创建前')
  },
  
  created() {
    console.log('created: 实例已创建')
    // 数据初始化
  },
  
  beforeMount() {
    console.log('beforeMount: DOM挂载前')
  },
  
  mounted() {
    console.log('mounted: DOM已挂载')
    this.timer = setInterval(() => {
      this.count++
    }, 1000)
  },
  
  beforeUpdate() {
    console.log('beforeUpdate: DOM更新前')
  },
  
  updated() {
    console.log('updated: DOM已更新')
  },
  
  beforeUnmount() {
    console.log('beforeUnmount: 组件卸载前')
    if (this.timer) {
      clearInterval(this.timer)
    }
  },
  
  unmounted() {
    console.log('unmounted: 组件已卸载')
  }
}
</script>
```

**面试重点**：生命周期执行顺序、cleanup清理工作、错误处理、Composition API优势

---

## 12. 组件的模板引用

### DOM 元素引用
```vue
<template>
  <div>
    <input 
      ref="inputRef"
      v-model="inputValue"
      placeholder="输入内容"
    />
    <button @click="focusInput">聚焦输入框</button>
    
    <canvas 
      ref="canvasRef" 
      width="400" 
      height="200"
    ></canvas>
    <button @click="drawOnCanvas">绘制</button>
    
    <!-- 动态ref -->
    <div 
      v-for="item in list"
      :key="item.id"
      :ref="el => setItemRef(el, item.id)"
    >
      {{ item.name }}
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'

const inputRef = ref(null)
const canvasRef = ref(null)
const inputValue = ref('')

// 存储动态ref
const itemRefs = ref(new Map())

const list = ref([
  { id: 1, name: '项目1' },
  { id: 2, name: '项目2' },
  { id: 3, name: '项目3' }
])

const focusInput = () => {
  inputRef.value?.focus()
}

const drawOnCanvas = () => {
  const canvas = canvasRef.value
  if (canvas) {
    const ctx = canvas.getContext('2d')
    ctx.fillStyle = 'blue'
    ctx.fillRect(10, 10, 100, 50)
    ctx.fillStyle = 'red'
    ctx.font = '20px Arial'
    ctx.fillText('Hello Canvas', 50, 100)
  }
}

const setItemRef = (el, id) => {
  if (el) {
    itemRefs.value.set(id, el)
  } else {
    itemRefs.value.delete(id)
  }
}

onMounted(() => {
  // 组件挂载后可以访问DOM元素
  console.log('输入框元素:', inputRef.value)
  console.log('画布元素:', canvasRef.value)
  
  // 自动聚焦
  nextTick(() => {
    inputRef.value?.focus()
  })
})
</script>
```

### 组件实例引用
```vue
<!-- 子组件 ChildComponent.vue -->
<template>
  <div>
    <h4>子组件</h4>
    <p>内部计数: {{ count }}</p>
    <button @click="increment">增加</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

const increment = () => {
  count.value++
}

const reset = () => {
  count.value = 0
}

const getCount = () => {
  return count.value
}

// 暴露给父组件的方法和数据
defineExpose({
  count,
  increment,
  reset,
  getCount
})
</script>
```

```vue
<!-- 父组件 -->
<template>
  <div>
    <h3>父组件</h3>
    
    <ChildComponent ref="childRef" />
    
    <div class="controls">
      <button @click="callChildMethod">调用子组件方法</button>
      <button @click="getChildData">获取子组件数据</button>
      <button @click="resetChild">重置子组件</button>
    </div>
    
    <p>从子组件获取的数据: {{ childData }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

const childRef = ref(null)
const childData = ref(null)

const callChildMethod = () => {
  // 调用子组件的方法
  childRef.value?.increment()
}

const getChildData = () => {
  // 获取子组件的数据
  if (childRef.value) {
    childData.value = childRef.value.getCount()
  }
}

const resetChild = () => {
  // 调用子组件的重置方法
  childRef.value?.reset()
  childData.value = null
}
</script>
```

### ref函数形式
```vue
<template>
  <div>
    <!-- 函数形式的ref -->
    <input :ref="setInputRef" placeholder="输入1" />
    <input :ref="setInputRef" placeholder="输入2" />
    <input :ref="setInputRef" placeholder="输入3" />
    
    <button @click="focusAll">聚焦所有输入框</button>
    <button @click="clearAll">清空所有输入框</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const inputRefs = ref([])

const setInputRef = (el) => {
  if (el) {
    inputRefs.value.push(el)
  }
}

const focusAll = () => {
  inputRefs.value.forEach(input => {
    input.focus()
  })
}

const clearAll = () => {
  inputRefs.value.forEach(input => {
    input.value = ''
  })
}

// 在组件更新时清理refs
watch(() => inputRefs.value.length, () => {
  // 重新收集refs
  inputRefs.value = []
})
</script>
```

### 与第三方库集成
```vue
<template>
  <div>
    <div ref="chartContainer" style="width: 400px; height: 300px;"></div>
    <button @click="updateChart">更新图表</button>
    <button @click="destroyChart">销毁图表</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
// 假设使用ECharts
// import * as echarts from 'echarts'

const chartContainer = ref(null)
let chartInstance = null

onMounted(() => {
  initChart()
})

onBeforeUnmount(() => {
  destroyChart()
})

const initChart = () => {
  if (chartContainer.value) {
    // chartInstance = echarts.init(chartContainer.value)
    // const option = {
    //   title: { text: '示例图表' },
    //   series: [{
    //     data: [10, 20, 30, 40, 50],
    //     type: 'line'
    //   }]
    // }
    // chartInstance.setOption(option)
    
    console.log('图表已初始化')
  }
}

const updateChart = () => {
  if (chartInstance) {
    // const newOption = {
    //   series: [{
    //     data: [Math.random() * 100, Math.random() * 100, Math.random() * 100],
    //     type: 'line'
    //   }]
    // }
    // chartInstance.setOption(newOption)
    
    console.log('图表已更新')
  }
}

const destroyChart = () => {
  if (chartInstance) {
    // chartInstance.dispose()
    chartInstance = null
    console.log('图表已销毁')
  }
}
</script>
```

**面试重点**：DOM访问、组件实例访问、defineExpose、第三方库集成、动态ref处理

---

## 面试常见综合题

### 1. 父子组件通信的完整示例
```vue
<!-- 父组件 -->
<template>
  <div>
    <h2>Todo 应用</h2>
    <TodoForm @add="addTodo" />
    <TodoList 
      :todos="todos" 
      @toggle="toggleTodo"
      @delete="deleteTodo"
      @edit="editTodo"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TodoForm from './TodoForm.vue'
import TodoList from './TodoList.vue'

const todos = ref([])

const addTodo = (text) => {
  todos.value.push({
    id: Date.now(),
    text,
    completed: false
  })
}

const toggleTodo = (id) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}

const deleteTodo = (id) => {
  const index = todos.value.findIndex(t => t.id === id)
  if (index > -1) {
    todos.value.splice(index, 1)
  }
}

const editTodo = (id, newText) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.text = newText
  }
}
</script>
```

### 2. 高级组件封装示例
```vue
<!-- 可复用的数据表格组件 -->
<template>
  <div class="data-table">
    <!-- 工具栏插槽 -->
    <div v-if="$slots.toolbar" class="toolbar">
      <slot name="toolbar" :selected="selectedRows"></slot>
    </div>
    
    <!-- 表格 -->
    <table>
      <thead>
        <tr>
          <th v-if="selectable">
            <input 
              type="checkbox" 
              :checked="allSelected"
              @change="toggleSelectAll"
            />
          </th>
          <th v-for="column in columns" :key="column.key">
            {{ column.title }}
          </th>
          <th v-if="$slots.actions">操作</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="row in data" :key="row[rowKey]">
          <td v-if="selectable">
            <input 
              type="checkbox"
              :checked="selectedRows.includes(row[rowKey])"
              @change="toggleSelect(row[rowKey])"
            />
          </td>
          <td v-for="column in columns" :key="column.key">
            <!-- 自定义渲染插槽 -->
            <slot 
              :name="`cell-${column.key}`"
              :row="row"
              :value="row[column.key]"
              :column="column"
            >
              {{ row[column.key] }}
            </slot>
          </td>
          <td v-if="$slots.actions">
            <slot name="actions" :row="row"></slot>
          </td>
        </tr>
      </tbody>
    </table>
    
    <!-- 分页插槽 -->
    <div v-if="$slots.pagination" class="pagination">
      <slot name="pagination"></slot>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  data: Array,
  columns: Array,
  rowKey: {
    type: String,
    default: 'id'
  },
  selectable: Boolean
})

const emit = defineEmits(['select', 'selectAll'])

const selectedRows = ref([])

const allSelected = computed(() => {
  return props.data.length > 0 && 
         selectedRows.value.length === props.data.length
})

const toggleSelect = (key) => {
  const index = selectedRows.value.indexOf(key)
  if (index > -1) {
    selectedRows.value.splice(index, 1)
  } else {
    selectedRows.value.push(key)
  }
  emit('select', selectedRows.value)
}

const toggleSelectAll = () => {
  if (allSelected.value) {
    selectedRows.value = []
  } else {
    selectedRows.value = props.data.map(row => row[props.rowKey])
  }
  emit('selectAll', selectedRows.value)
}
</script>
```

这些代码示例涵盖了Vue3组件系统的所有核心知识点，每个示例都简洁明了，便于理解和记忆。在面试中，您可以根据面试官的问题选择合适的代码片段进行说明，展现您对Vue3组件系统的深入理解。