# Vue面试准备指南

## 目录
1. [Vue基础概念](#vue基础概念)
2. [响应式原理](#响应式原理)
3. [组件化开发](#组件化开发)
4. [生命周期](#生命周期)
5. [Vue Router路由](#vue-router路由)
6. [状态管理](#状态管理)
7. [Vue3新特性](#vue3新特性)
8. [性能优化](#性能优化)
9. [工程化与部署](#工程化与部署)
10. [综合应用题](#综合应用题)

---

## Vue基础概念

### Q1: 什么是Vue.js？它的核心特性有哪些？

**答案：**
Vue.js是一个用于构建用户界面的渐进式JavaScript框架。

**核心特性：**
- **响应式数据绑定**：数据变化自动更新视图
- **组件化**：将UI拆分为可复用的独立组件
- **虚拟DOM**：通过虚拟DOM优化页面渲染性能
- **指令系统**：提供丰富的模板指令
- **渐进式**：可以逐步集成到现有项目中

**知识链：** 基础概念 → 核心特性 → 实际应用场景

### Q2: Vue的MVVM模式是什么？

**答案：**
MVVM是Model-View-ViewModel的缩写：

- **Model（模型）**：数据层，负责处理数据逻辑
- **View（视图）**：UI层，负责页面显示
- **ViewModel（视图模型）**：Vue实例，连接Model和View

**工作原理：**
```javascript
// Model (数据)
data: {
  message: 'Hello Vue!'
}

// View (模板)
<div>{{ message }}</div>

// ViewModel (Vue实例)
new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue!'
  }
})
```

**知识链：** 设计模式 → MVVM原理 → 数据绑定机制

---

## 响应式原理

### Q3: Vue2和Vue3的响应式原理有什么区别？

**答案：**

**Vue2响应式原理（Object.defineProperty）：**
```javascript
// Vue2 响应式实现
Object.defineProperty(obj, 'key', {
  get() {
    // 依赖收集
    return value;
  },
  set(newVal) {
    // 触发更新
    value = newVal;
    notify();
  }
});
```

**Vue3响应式原理（Proxy）：**
```javascript
// Vue3 响应式实现
const proxy = new Proxy(target, {
  get(target, key) {
    // 依赖追踪
    track(target, key);
    return target[key];
  },
  set(target, key, value) {
    target[key] = value;
    // 触发更新
    trigger(target, key);
    return true;
  }
});
```

**对比：**
| 特性 | Vue2 | Vue3 |
|------|------|------|
| 实现方式 | Object.defineProperty | Proxy |
| 数组变化检测 | 需要特殊处理 | 原生支持 |
| 动态属性添加 | 需要Vue.set | 原生支持 |
| 性能 | 初始化时递归遍历 | 懒代理 |
| 嵌套对象 | 深度递归 | 按需代理 |

**知识链：** 响应式概念 → 实现原理 → 性能对比 → 使用场景

### Q4: Vue是如何检测数组变化的？

**答案：**

**Vue2数组检测：**
Vue2重写了数组的7个变异方法：
```javascript
const arrayMethods = ['push', 'pop', 'shift', 'unshift', 'splice', 'sort', 'reverse'];

arrayMethods.forEach(method => {
  const original = Array.prototype[method];
  def(arrayProto, method, function(...args) {
    const result = original.apply(this, args);
    // 通知依赖更新
    ob.dep.notify();
    return result;
  });
});
```

**Vue3数组检测：**
通过Proxy直接监听数组操作：
```javascript
const proxy = new Proxy(arr, {
  set(target, key, value) {
    const result = Reflect.set(target, key, value);
    // 自动触发更新
    trigger(target, key);
    return result;
  }
});
```

**知识链：** 数组响应式 → 变异方法 → 原理实现 → 注意事项

---

## 组件化开发

### Q5: Vue组件间的通信方式有哪些？

**答案：**

**1. 父子组件通信：**
```javascript
// 父组件传递数据给子组件 (props)
<child-component :message="parentData"></child-component>

// 子组件向父组件传递数据 ($emit)
// 子组件
this.$emit('custom-event', data);
// 父组件
<child-component @custom-event="handleEvent"></child-component>
```

**2. 兄弟组件通信：**
```javascript
// EventBus
const EventBus = new Vue();
EventBus.$emit('event-name', data);
EventBus.$on('event-name', callback);
```

**3. 跨级组件通信：**
```javascript
// provide/inject
// 祖先组件
provide: {
  theme: 'dark'
}
// 后代组件
inject: ['theme']
```

**4. 全局状态管理：**
```javascript
// Vuex/Pinia
store.commit('SET_DATA', data);
```

**知识链：** 组件通信需求 → 通信方式选择 → 具体实现 → 最佳实践

### Q6: 什么是插槽(Slot)？有哪些类型？

**答案：**

插槽是Vue提供的内容分发机制，允许父组件向子组件传递模板内容。

**1. 默认插槽：**
```javascript
// 子组件
<template>
  <div class="container">
    <slot></slot>
  </div>
</template>

// 父组件
<child-component>
  <p>这是插槽内容</p>
</child-component>
```

**2. 具名插槽：**
```javascript
// 子组件
<template>
  <div>
    <header>
      <slot name="header"></slot>
    </header>
    <main>
      <slot></slot>
    </main>
  </div>
</template>

// 父组件
<child-component>
  <template v-slot:header>
    <h1>标题</h1>
  </template>
  <p>默认内容</p>
</child-component>
```

**3. 作用域插槽：**
```javascript
// 子组件
<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <slot :item="item"></slot>
    </li>
  </ul>
</template>

// 父组件
<child-component>
  <template v-slot:default="slotProps">
    <span>{{ slotProps.item.name }}</span>
  </template>
</child-component>
```

**知识链：** 内容分发需求 → 插槽类型 → 使用场景 → 高级用法

---

## 生命周期

### Q7: Vue的生命周期钩子有哪些？分别在什么时候调用？

**答案：**

**Vue2生命周期：**

**创建阶段：**
- **beforeCreate**：实例初始化后，数据观测和事件配置之前
- **created**：实例创建完成，数据观测、属性和方法的运算、事件回调已配置

**挂载阶段：**
- **beforeMount**：挂载开始之前，render函数首次被调用
- **mounted**：实例挂载完成，DOM已创建

**更新阶段：**
- **beforeUpdate**：数据更新时调用，虚拟DOM重新渲染之前
- **updated**：虚拟DOM重新渲染完成后调用

**销毁阶段：**
- **beforeDestroy**：实例销毁之前调用
- **destroyed**：实例销毁后调用

**Vue3生命周期对比：**
```javascript
// Vue2 -> Vue3
beforeCreate -> setup()
created -> setup()
beforeMount -> onBeforeMount
mounted -> onMounted
beforeUpdate -> onBeforeUpdate
updated -> onUpdated
beforeDestroy -> onBeforeUnmount
destroyed -> onUnmounted
```

**知识链：** 组件生命周期 → 钩子函数时机 → 实际应用场景 → 注意事项

### Q8: 在哪个生命周期中发送异步请求？为什么？

**答案：**

**推荐在created或mounted中发送异步请求。**

**选择原则：**

**1. created（推荐）：**
```javascript
created() {
  // 优点：更早获取数据，减少页面loading时间
  this.fetchData();
}
```

**2. mounted：**
```javascript
mounted() {
  // 优点：DOM已存在，可以直接操作DOM
  this.fetchData();
}
```

**对比分析：**
- **时机**：created更早，mounted时DOM已就绪
- **服务端渲染**：created在服务端和客户端都会执行，mounted只在客户端执行
- **DOM操作**：如果请求后需要操作DOM，选择mounted

**最佳实践：**
```javascript
async created() {
  try {
    this.loading = true;
    const data = await this.fetchData();
    this.data = data;
  } catch (error) {
    this.error = error;
  } finally {
    this.loading = false;
  }
}
```

**知识链：** 异步请求时机 → 生命周期选择 → 性能考虑 → 错误处理

---

## Vue Router路由

### Q9: Vue Router有哪些路由模式？它们的区别是什么？

**答案：**

**1. hash模式（默认）：**
```javascript
const router = new VueRouter({
  mode: 'hash',
  routes: [...]
});
// URL: http://example.com/#/user/123
```

**2. history模式：**
```javascript
const router = new VueRouter({
  mode: 'history',
  routes: [...]
});
// URL: http://example.com/user/123
```

**对比：**
| 特性 | hash模式 | history模式 |
|------|----------|-------------|
| URL外观 | 有#号 | 无#号，更美观 |
| 实现原理 | hashchange事件 | HTML5 History API |
| 服务器配置 | 无需配置 | 需要配置fallback |
| 兼容性 | 兼容性好 | IE10+ |
| SEO | 不友好 | 友好 |

**history模式服务器配置：**
```nginx
# Nginx配置
location / {
  try_files $uri $uri/ /index.html;
}
```

**知识链：** 路由模式概念 → 实现原理 → 使用场景 → 服务器配置

### Q10: 什么是路由守卫？有哪些类型？

**答案：**

路由守卫是Vue Router提供的导航控制功能，用于在路由跳转前后执行相应的逻辑。

**1. 全局守卫：**
```javascript
// 全局前置守卫
router.beforeEach((to, from, next) => {
  // 权限检查
  if (to.meta.requiresAuth && !isAuthenticated) {
    next('/login');
  } else {
    next();
  }
});

// 全局解析守卫
router.beforeResolve((to, from, next) => {
  next();
});

// 全局后置钩子
router.afterEach((to, from) => {
  // 页面标题设置
  document.title = to.meta.title || 'Default Title';
});
```

**2. 路由独享守卫：**
```javascript
const routes = [
  {
    path: '/admin',
    component: Admin,
    beforeEnter: (to, from, next) => {
      // 仅对此路由有效
      if (checkAdminPermission()) {
        next();
      } else {
        next('/403');
      }
    }
  }
];
```

**3. 组件内守卫：**
```javascript
export default {
  beforeRouteEnter(to, from, next) {
    // 在渲染该组件的对应路由被 confirm 前调用
    next(vm => {
      // 通过 vm 访问组件实例
    });
  },
  beforeRouteUpdate(to, from, next) {
    // 在当前路由改变，但是该组件被复用时调用
    next();
  },
  beforeRouteLeave(to, from, next) {
    // 导航离开该组件的对应路由时调用
    if (this.hasUnsavedChanges) {
      if (confirm('有未保存的更改，确定离开吗？')) {
        next();
      } else {
        next(false);
      }
    } else {
      next();
    }
  }
};
```

**知识链：** 导航控制需求 → 守卫类型 → 执行顺序 → 实际应用

---

## 状态管理

### Q11: Vuex和Pinia的区别是什么？

**答案：**

**Vuex特点：**
```javascript
// Vuex store
const store = new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    increment(state) {
      state.count++;
    }
  },
  actions: {
    incrementAsync({ commit }) {
      setTimeout(() => {
        commit('increment');
      }, 1000);
    }
  },
  getters: {
    doubleCount: state => state.count * 2
  }
});
```

**Pinia特点：**
```javascript
// Pinia store
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0
  }),
  getters: {
    doubleCount: (state) => state.count * 2
  },
  actions: {
    increment() {
      this.count++;
    },
    async incrementAsync() {
      await new Promise(resolve => setTimeout(resolve, 1000));
      this.increment();
    }
  }
});
```

**对比：**
| 特性 | Vuex | Pinia |
|------|------|-------|
| TypeScript支持 | 需要额外配置 | 原生支持 |
| 代码分割 | 通过modules | 天然支持 |
| 异步操作 | 需要actions | actions直接支持 |
| DevTools | 支持 | 更好的支持 |
| 包大小 | 较大 | 更小 |
| Vue3支持 | 需要Vuex4 | 原生支持 |

**知识链：** 状态管理需求 → Vuex/Pinia特点 → 选择标准 → 迁移策略

### Q12: 什么时候使用Vuex/Pinia？

**答案：**

**使用场景判断：**

**需要使用状态管理的情况：**
1. **多个组件共享状态**
2. **跨组件层级深度通信**
3. **需要持久化状态**
4. **复杂的状态变化逻辑**
5. **需要状态历史记录/时间旅行**

**不需要使用的情况：**
```javascript
// 简单的父子组件通信
// 使用props/$emit就够了
<child-component :data="data" @update="handleUpdate"></child-component>

// 兄弟组件少量通信
// 使用EventBus或提升状态到共同父组件
```

**判断标准：**
- **组件数量**：超过3个组件需要共享状态
- **嵌套层级**：跨越3层以上组件
- **状态复杂度**：状态变化逻辑复杂
- **团队规模**：多人协作开发

**最佳实践：**
```javascript
// 合理的store结构
export const useUserStore = defineStore('user', {
  state: () => ({
    userInfo: null,
    permissions: [],
    preferences: {}
  }),
  
  getters: {
    isAuthenticated: (state) => !!state.userInfo,
    hasPermission: (state) => (permission) => {
      return state.permissions.includes(permission);
    }
  },
  
  actions: {
    async login(credentials) {
      const response = await api.login(credentials);
      this.userInfo = response.user;
      this.permissions = response.permissions;
    }
  }
});
```

**知识链：** 状态管理需求分析 → 使用场景判断 → 架构设计 → 最佳实践

---

## Vue3新特性

### Q13: Composition API相比Options API有什么优势？

**答案：**

**Options API（Vue2风格）：**
```javascript
export default {
  data() {
    return {
      count: 0,
      doubled: 0
    };
  },
  methods: {
    increment() {
      this.count++;
    }
  },
  computed: {
    doubled() {
      return this.count * 2;
    }
  },
  mounted() {
    console.log('mounted');
  }
};
```

**Composition API（Vue3风格）：**
```javascript
import { ref, computed, onMounted } from 'vue';

export default {
  setup() {
    const count = ref(0);
    const doubled = computed(() => count.value * 2);
    
    const increment = () => {
      count.value++;
    };
    
    onMounted(() => {
      console.log('mounted');
    });
    
    return {
      count,
      doubled,
      increment
    };
  }
};
```

**优势对比：**

**1. 逻辑复用：**
```javascript
// Composition API - 可抽取逻辑
function useCounter() {
  const count = ref(0);
  const increment = () => count.value++;
  return { count, increment };
}

// 多个组件可以复用
const { count, increment } = useCounter();
```

**2. TypeScript支持：**
```javascript
// 更好的类型推断
const count = ref<number>(0);
const user = reactive<User>({
  name: '',
  age: 0
});
```

**3. 代码组织：**
- **Options API**：按选项类型组织（data、methods、computed分离）
- **Composition API**：按功能逻辑组织（相关逻辑聚合在一起）

**知识链：** API风格对比 → 逻辑复用 → TypeScript支持 → 代码组织

### Q14: ref和reactive的区别是什么？

**答案：**

**ref用法：**
```javascript
import { ref } from 'vue';

// 基本类型
const count = ref(0);
const message = ref('hello');

// 访问值需要.value
console.log(count.value); // 0
count.value = 1;

// 对象类型
const user = ref({ name: 'John', age: 30 });
user.value.name = 'Jane'; // 需要.value
```

**reactive用法：**
```javascript
import { reactive } from 'vue';

// 对象类型
const user = reactive({ name: 'John', age: 30 });
user.name = 'Jane'; // 直接访问属性

// 数组
const list = reactive([1, 2, 3]);
list.push(4); // 直接操作数组
```

**区别对比：**

| 特性 | ref | reactive |
|------|-----|----------|
| 适用类型 | 所有类型 | 只适用于对象/数组 |
| 访问方式 | 需要.value | 直接访问属性 |
| 模板中 | 自动解包 | 直接使用 |
| 解构 | 失去响应性 | 失去响应性 |
| TypeScript | 更好的支持 | 需要类型断言 |

**选择原则：**
```javascript
// 基本类型 -> ref
const count = ref(0);
const loading = ref(false);

// 对象类型 -> reactive（推荐）
const form = reactive({
  name: '',
  email: ''
});

// 需要整体替换对象 -> ref
const userList = ref([]);
userList.value = newList; // 可以整体替换
```

**避免解构失去响应性：**
```javascript
// 错误：失去响应性
const { name, age } = reactive({ name: 'John', age: 30 });

// 正确：使用toRefs
const user = reactive({ name: 'John', age: 30 });
const { name, age } = toRefs(user);
```

**知识链：** 响应式API → 使用场景 → 最佳实践 → 常见问题

---

## 性能优化

### Q15: Vue应用的性能优化策略有哪些？

**答案：**

**1. 代码层面优化：**

**组件懒加载：**
```javascript
// 路由懒加载
const Home = () => import('./views/Home.vue');

// 组件懒加载
components: {
  AsyncComponent: () => import('./AsyncComponent.vue')
}
```

**计算属性缓存：**
```javascript
// 使用计算属性代替方法
computed: {
  filteredList() {
    return this.list.filter(item => item.active);
  }
}
```

**v-if vs v-show：**
```javascript
// 频繁切换使用v-show
<div v-show="isVisible">内容</div>

// 条件很少改变使用v-if
<div v-if="userRole === 'admin'">管理面板</div>
```

**2. 长列表优化：**
```javascript
// 虚拟滚动
<virtual-list
  :size="50"
  :remain="8"
  :bench="5"
>
  <item v-for="item in items" :key="item.id" />
</virtual-list>

// 分页加载
data() {
  return {
    pageSize: 20,
    currentPage: 1
  };
}
```

**3. 图片优化：**
```javascript
// 懒加载
<img v-lazy="imageSrc" />

// 渐进式图片
<progressive-img :src="highResSrc" :placeholder="lowResSrc" />
```

**4. 事件处理优化：**
```javascript
// 防抖
methods: {
  search: debounce(function(value) {
    // 搜索逻辑
  }, 300)
}

// 事件委托
<ul @click="handleItemClick">
  <li v-for="item in items" :data-id="item.id">{{ item.name }}</li>
</ul>
```

**5. 构建优化：**
```javascript
// webpack配置
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          name: 'vendor',
          test: /[\\/]node_modules[\\/]/
        }
      }
    }
  }
};
```

**知识链：** 性能问题识别 → 优化策略 → 工具使用 → 效果评估

### Q16: 如何避免Vue应用中的内存泄漏？

**答案：**

**1. 组件销毁时清理：**
```javascript
export default {
  data() {
    return {
      timer: null,
      observer: null
    };
  },
  mounted() {
    // 定时器
    this.timer = setInterval(() => {
      // 定时任务
    }, 1000);
    
    // 事件监听
    window.addEventListener('resize', this.handleResize);
    
    // 观察器
    this.observer = new IntersectionObserver(callback);
  },
  beforeDestroy() {
    // 清理定时器
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
    
    // 移除事件监听
    window.removeEventListener('resize', this.handleResize);
    
    // 断开观察器
    if (this.observer) {
      this.observer.disconnect();
      this.observer = null;
    }
  }
};
```

**2. 正确使用EventBus：**
```javascript
// 错误：只监听不清理
created() {
  EventBus.$on('custom-event', this.handleEvent);
}

// 正确：记得清理
created() {
  EventBus.$on('custom-event', this.handleEvent);
},
beforeDestroy() {
  EventBus.$off('custom-event', this.handleEvent);
}
```

**3. 避免闭包陷阱：**
```javascript
// 容易造成内存泄漏
methods: {
  createCallback() {
    const largeData = new Array(1000000);
    return () => {
      // 闭包引用了largeData
      console.log('callback');
    };
  }
}

// 改进
methods: {
  createCallback() {
    return () => {
      console.log('callback');
    };
  }
}
```

**4. WeakMap使用：**
```javascript
// 使用WeakMap避免强引用
const elementData = new WeakMap();

// DOM元素被删除时，对应的数据也会被回收
elementData.set(element, { data: 'some data' });
```

**知识链：** 内存泄漏原因 → 预防策略 → 检测工具 → 最佳实践

---

## 工程化与部署

### Q17: Vue项目的构建部署流程是什么？

**答案：**

**1. 开发环境配置：**
```javascript
// vue.config.js
module.exports = {
  devServer: {
    port: 8080,
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true
      }
    }
  },
  configureWebpack: {
    resolve: {
      alias: {
        '@': path.resolve(__dirname, 'src')
      }
    }
  }
};
```

**2. 构建配置：**
```javascript
// 生产环境构建
npm run build

// 构建分析
npm run build --report
```

**3. 环境配置：**
```javascript
// .env.development
VUE_APP_API_URL=http://localhost:3000/api

// .env.production  
VUE_APP_API_URL=https://api.example.com
```

**4. Docker部署：**
```dockerfile
# Dockerfile
FROM node:16-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
```

**5. CI/CD流程：**
```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm ci
      - run: npm run test
      - run: npm run build
      - run: npm run deploy
```

**知识链：** 开发配置 → 构建优化 → 部署策略 → 监控维护

---

## 综合应用题

### Q18: 设计一个可复用的Table组件，需要支持排序、分页、筛选功能

**答案：**

**组件设计思路：**

**1. 组件接口设计：**
```javascript
// Table.vue 组件
<template>
  <div class="table-container">
    <!-- 筛选器 -->
    <div class="filters" v-if="filters.length">
      <div v-for="filter in filters" :key="filter.key" class="filter-item">
        <label>{{ filter.label }}</label>
        <select v-model="filterValues[filter.key]" @change="handleFilter">
          <option value="">全部</option>
          <option v-for="option in filter.options" :value="option.value">
            {{ option.label }}
          </option>
        </select>
      </div>
    </div>
    
    <!-- 表格 -->
    <table class="table">
      <thead>
        <tr>
          <th v-for="column in columns" :key="column.key" 
              @click="handleSort(column.key)"
              :class="{ sortable: column.sortable }">
            {{ column.title }}
            <span v-if="column.sortable" class="sort-indicator">
              <i :class="getSortClass(column.key)"></i>
            </span>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in paginatedData" :key="item[rowKey]">
          <td v-for="column in columns" :key="column.key">
            <slot :name="column.key" :record="item" :value="item[column.key]">
              {{ item[column.key] }}
            </slot>
          </td>
        </tr>
      </tbody>
    </table>
    
    <!-- 分页器 -->
    <div class="pagination" v-if="showPagination">
      <button @click="prevPage" :disabled="currentPage === 1">上一页</button>
      <span>{{ currentPage }} / {{ totalPages }}</span>
      <button @click="nextPage" :disabled="currentPage === totalPages">下一页</button>
    </div>
  </div>
</template>
```

**2. 组件逻辑实现：**
```javascript
<script>
export default {
  name: 'DataTable',
  props: {
    data: {
      type: Array,
      default: () => []
    },
    columns: {
      type: Array,
      required: true
    },
    filters: {
      type: Array,
      default: () => []
    },
    pageSize: {
      type: Number,
      default: 10
    },
    showPagination: {
      type: Boolean,
      default: true
    },
    rowKey: {
      type: String,
      default: 'id'
    }
  },
  
  data() {
    return {
      currentPage: 1,
      sortKey: '',
      sortOrder: '', // 'asc' | 'desc' | ''
      filterValues: {}
    };
  },
  
  computed: {
    // 筛选后的数据
    filteredData() {
      let result = this.data;
      
      Object.keys(this.filterValues).forEach(key => {
        const value = this.filterValues[key];
        if (value) {
          result = result.filter(item => item[key] === value);
        }
      });
      
      return result;
    },
    
    // 排序后的数据
    sortedData() {
      if (!this.sortKey) return this.filteredData;
      
      return [...this.filteredData].sort((a, b) => {
        const aVal = a[this.sortKey];
        const bVal = b[this.sortKey];
        
        if (this.sortOrder === 'asc') {
          return aVal > bVal ? 1 : -1;
        } else {
          return aVal < bVal ? 1 : -1;
        }
      });
    },
    
    // 分页后的数据
    paginatedData() {
      if (!this.showPagination) return this.sortedData;
      
      const start = (this.currentPage - 1) * this.pageSize;
      const end = start + this.pageSize;
      return this.sortedData.slice(start, end);
    },
    
    totalPages() {
      return Math.ceil(this.sortedData.length / this.pageSize);
    }
  },
  
  methods: {
    handleSort(key) {
      const column = this.columns.find(col => col.key === key);
      if (!column || !column.sortable) return;
      
      if (this.sortKey === key) {
        // 循环切换排序状态：asc -> desc -> none
        if (this.sortOrder === 'asc') {
          this.sortOrder = 'desc';
        } else if (this.sortOrder === 'desc') {
          this.sortKey = '';
          this.sortOrder = '';
        }
      } else {
        this.sortKey = key;
        this.sortOrder = 'asc';
      }
      
      this.currentPage = 1; // 重置到第一页
    },
    
    getSortClass(key) {
      if (this.sortKey !== key) return '';
      return this.sortOrder === 'asc' ? 'sort-asc' : 'sort-desc';
    },
    
    handleFilter() {
      this.currentPage = 1; // 筛选后重置到第一页
    },
    
    prevPage() {
      if (this.currentPage > 1) {
        this.currentPage--;
      }
    },
    
    nextPage() {
      if (this.currentPage < this.totalPages) {
        this.currentPage++;
      }
    }
  }
};
</script>
```

**3. 使用示例：**
```javascript
<template>
  <DataTable
    :data="tableData"
    :columns="columns"
    :filters="filters"
    :page-size="15"
    row-key="id"
  >
    <!-- 自定义操作列 -->
    <template #actions="{ record }">
      <button @click="edit(record)">编辑</button>
      <button @click="delete(record)">删除</button>
    </template>
  </DataTable>
</template>

<script>
export default {
  data() {
    return {
      tableData: [
        { id: 1, name: '张三', age: 25, status: 'active' },
        { id: 2, name: '李四', age: 30, status: 'inactive' }
      ],
      columns: [
        { key: 'name', title: '姓名', sortable: true },
        { key: 'age', title: '年龄', sortable: true },
        { key: 'status', title: '状态' },
        { key: 'actions', title: '操作' }
      ],
      filters: [
        {
          key: 'status',
          label: '状态',
          options: [
            { value: 'active', label: '激活' },
            { value: 'inactive', label: '未激活' }
          ]
        }
      ]
    };
  }
};
</script>
```

**知识链：** 组件设计原则 → 功能模块化 → 插槽使用 → 性能优化

### Q19: 如何实现一个Vue的权限控制系统？

**答案：**

**权限控制系统设计：**

**1. 权限数据结构：**
```javascript
// 权限配置
const permissions = {
  'user:read': '查看用户',
  'user:write': '编辑用户', 
  'user:delete': '删除用户',
  'order:read': '查看订单',
  'order:write': '编辑订单'
};

// 角色配置
const roles = {
  admin: ['user:read', 'user:write', 'user:delete', 'order:read', 'order:write'],
  user: ['user:read', 'order:read'],
  guest: []
};
```

**2. 权限Store：**
```javascript
// stores/permission.js
import { defineStore } from 'pinia';

export const usePermissionStore = defineStore('permission', {
  state: () => ({
    userRoles: [],
    userPermissions: [],
    routes: []
  }),
  
  getters: {
    hasPermission: (state) => (permission) => {
      return state.userPermissions.includes(permission);
    },
    
    hasRole: (state) => (role) => {
      return state.userRoles.includes(role);
    },
    
    hasAnyPermission: (state) => (permissions) => {
      return permissions.some(permission => 
        state.userPermissions.includes(permission)
      );
    }
  },
  
  actions: {
    async fetchPermissions() {
      const response = await api.getUserPermissions();
      this.userRoles = response.roles;
      this.userPermissions = response.permissions;
      this.generateRoutes();
    },
    
    generateRoutes() {
      // 根据权限生成动态路由
      this.routes = filterRoutes(asyncRoutes, this.userPermissions);
    }
  }
});
```

**3. 路由权限控制：**
```javascript
// router/index.js
const router = createRouter({
  history: createWebHistory(),
  routes: constantRoutes
});

// 全局路由守卫
router.beforeEach(async (to, from, next) => {
  const userStore = useUserStore();
  const permissionStore = usePermissionStore();
  
  if (userStore.token) {
    if (to.path === '/login') {
      next('/');
    } else {
      // 检查是否已获取用户权限
      if (!permissionStore.userPermissions.length) {
        try {
          await permissionStore.fetchPermissions();
          // 动态添加路由
          permissionStore.routes.forEach(route => {
            router.addRoute(route);
          });
          next({ ...to, replace: true });
        } catch (error) {
          next('/login');
        }
      } else {
        // 检查路由权限
        if (hasRoutePermission(to, permissionStore.userPermissions)) {
          next();
        } else {
          next('/403');
        }
      }
    }
  } else {
    // 白名单页面
    if (whiteList.includes(to.path)) {
      next();
    } else {
      next('/login');
    }
  }
});

// 权限检查函数
function hasRoutePermission(route, permissions) {
  if (route.meta && route.meta.permissions) {
    return route.meta.permissions.some(permission => 
      permissions.includes(permission)
    );
  }
  return true;
}
```

**4. 组件权限指令：**
```javascript
// directives/permission.js
export default {
  mounted(el, binding) {
    const { value } = binding;
    const permissionStore = usePermissionStore();
    
    if (value && value instanceof Array && value.length > 0) {
      const hasPermission = value.some(permission => 
        permissionStore.hasPermission(permission)
      );
      
      if (!hasPermission) {
        el.parentNode && el.parentNode.removeChild(el);
      }
    }
  }
};

// 使用指令
<button v-permission="['user:delete']">删除用户</button>
```

**5. 权限组件封装：**
```javascript
// components/Permission.vue
<template>
  <div v-if="hasPermission">
    <slot></slot>
  </div>
</template>

<script>
import { usePermissionStore } from '@/stores/permission';

export default {
  name: 'Permission',
  props: {
    permissions: {
      type: Array,
      default: () => []
    },
    roles: {
      type: Array,
      default: () => []
    }
  },
  
  computed: {
    hasPermission() {
      const permissionStore = usePermissionStore();
      
      if (this.permissions.length) {
        return this.permissions.some(permission =>
          permissionStore.hasPermission(permission)
        );
      }
      
      if (this.roles.length) {
        return this.roles.some(role =>
          permissionStore.hasRole(role)
        );
      }
      
      return true;
    }
  }
};
</script>

<!-- 使用组件 -->
<Permission :permissions="['user:write']">
  <button>编辑用户</button>
</Permission>
```

**6. 动态路由配置：**
```javascript
// router/asyncRoutes.js
export const asyncRoutes = [
  {
    path: '/user',
    component: Layout,
    meta: {
      title: '用户管理',
      permissions: ['user:read']
    },
    children: [
      {
        path: 'list',
        component: () => import('@/views/user/list.vue'),
        meta: {
          title: '用户列表',
          permissions: ['user:read']
        }
      },
      {
        path: 'create',
        component: () => import('@/views/user/create.vue'),
        meta: {
          title: '新建用户',
          permissions: ['user:write']
        }
      }
    ]
  }
];

// 路由过滤函数
function filterRoutes(routes, permissions) {
  const res = [];
  
  routes.forEach(route => {
    const tmp = { ...route };
    
    if (hasRoutePermission(tmp, permissions)) {
      if (tmp.children) {
        tmp.children = filterRoutes(tmp.children, permissions);
      }
      res.push(tmp);
    }
  });
  
  return res;
}
```

**知识链：** 权限系统设计 → 路由控制 → 组件权限 → 数据权限 → 安全考虑

---

## 总结

这份Vue面试准备指南涵盖了Vue开发中的核心概念和常见面试问题。每个知识点都包含了：

1. **清晰的问题定义**
2. **详细的原理解释**
3. **实际代码示例**
4. **对比分析**
5. **最佳实践建议**
6. **知识链路梳理**

**复习建议：**
- 按照知识链路循序渐进学习
- 结合实际项目经验理解概念
- 多做代码练习加深印象
- 关注Vue3新特性和最佳实践
- 准备具体的项目经验分享

**面试技巧：**
- 先回答核心概念，再展开细节
- 结合实际项目经验举例
- 主动提及相关的性能优化点
- 展示对技术发展趋势的了解
- 准备好技术选型的理由说明
