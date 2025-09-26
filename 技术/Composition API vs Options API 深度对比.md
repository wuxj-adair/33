我来重新详细展示Composition API相比Options API的优势，通过更具体和复杂的例子来充分表现差异。

# Composition API vs Options API 深度对比

## 1. 复杂业务场景：用户资料管理页面

让我们通过一个包含多种功能的复杂组件来对比两种API的差异：

### Options API 实现（代码分散，难以维护）

```javascript
<template>
  <div class="user-profile">
    <!-- 用户基本信息 -->
    <div class="user-info">
      <div v-if="userLoading">加载用户信息中...</div>
      <div v-else-if="userError">{{ userError }}</div>
      <div v-else>
        <img :src="userInfo.avatar" :alt="userInfo.name">
        <h2>{{ userInfo.name }}</h2>
        <p>{{ userInfo.email }}</p>
        <button @click="editUserInfo">编辑资料</button>
      </div>
    </div>

    <!-- 文章列表 -->
    <div class="posts">
      <h3>我的文章 ({{ postsCount }})</h3>
      <div v-if="postsLoading">加载文章中...</div>
      <div v-for="post in filteredPosts" :key="post.id">
        <h4>{{ post.title }}</h4>
        <p>{{ post.excerpt }}</p>
        <span>{{ formatDate(post.createdAt) }}</span>
      </div>
      <input v-model="postsSearchQuery" placeholder="搜索文章...">
      <select v-model="postsFilter">
        <option value="">全部</option>
        <option value="published">已发布</option>
        <option value="draft">草稿</option>
      </select>
      <button @click="loadMorePosts" :disabled="!hasMorePosts">加载更多</button>
    </div>

    <!-- 收藏列表 -->
    <div class="favorites">
      <h3>收藏夹 ({{ favoritesCount }})</h3>
      <div v-if="favoritesLoading">加载收藏中...</div>
      <div v-for="favorite in paginatedFavorites" :key="favorite.id">
        <h4>{{ favorite.title }}</h4>
        <button @click="removeFavorite(favorite.id)">取消收藏</button>
      </div>
      <div class="pagination">
        <button @click="favoritesPrevPage" :disabled="favoritesPage === 1">上一页</button>
        <span>{{ favoritesPage }} / {{ favoritesTotalPages }}</span>
        <button @click="favoritesNextPage" :disabled="!hasMoreFavorites">下一页</button>
      </div>
    </div>

    <!-- 设置面板 -->
    <div class="settings">
      <h3>设置</h3>
      <div>
        <label>
          <input type="checkbox" v-model="emailNotifications" @change="updateSettings">
          邮件通知
        </label>
      </div>
      <div>
        <label>
          <input type="checkbox" v-model="darkMode" @change="updateSettings">
          深色模式
        </label>
      </div>
      <div>
        <select v-model="language" @change="updateSettings">
          <option value="zh">中文</option>
          <option value="en">English</option>
        </select>
      </div>
    </div>

    <!-- 统计信息 -->
    <div class="stats">
      <h3>统计</h3>
      <div v-if="statsLoading">加载统计中...</div>
      <div v-else>
        <p>总访问量: {{ stats.totalViews }}</p>
        <p>今日访问: {{ stats.todayViews }}</p>
        <p>点赞数: {{ stats.totalLikes }}</p>
        <canvas ref="chartCanvas" width="400" height="200"></canvas>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    userId: {
      type: String,
      required: true
    }
  },
  
  data() {
    return {
      // 用户信息相关
      userInfo: null,
      userLoading: false,
      userError: null,
      
      // 文章相关
      posts: [],
      postsLoading: false,
      postsSearchQuery: '',
      postsFilter: '',
      postsPage: 1,
      postsPerPage: 10,
      hasMorePosts: true,
      
      // 收藏相关
      favorites: [],
      favoritesLoading: false,
      favoritesPage: 1,
      favoritesPerPage: 5,
      
      // 设置相关
      emailNotifications: true,
      darkMode: false,
      language: 'zh',
      
      // 统计相关
      stats: null,
      statsLoading: false,
      chart: null,
      
      // 定时器
      statsTimer: null,
      autoSaveTimer: null
    }
  },
  
  computed: {
    // 文章相关计算属性
    filteredPosts() {
      let filtered = this.posts
      
      if (this.postsSearchQuery) {
        filtered = filtered.filter(post => 
          post.title.toLowerCase().includes(this.postsSearchQuery.toLowerCase())
        )
      }
      
      if (this.postsFilter) {
        filtered = filtered.filter(post => post.status === this.postsFilter)
      }
      
      return filtered
    },
    
    postsCount() {
      return this.filteredPosts.length
    },
    
    // 收藏相关计算属性
    paginatedFavorites() {
      const start = (this.favoritesPage - 1) * this.favoritesPerPage
      return this.favorites.slice(start, start + this.favoritesPerPage)
    },
    
    favoritesCount() {
      return this.favorites.length
    },
    
    favoritesTotalPages() {
      return Math.ceil(this.favorites.length / this.favoritesPerPage)
    },
    
    hasMoreFavorites() {
      return this.favoritesPage < this.favoritesTotalPages
    }
  },
  
  watch: {
    // 监听用户ID变化
    userId: {
      immediate: true,
      handler(newId) {
        if (newId) {
          this.fetchUserInfo()
          this.fetchPosts()
          this.fetchFavorites()
          this.fetchStats()
        }
      }
    },
    
    // 监听搜索和过滤变化
    postsSearchQuery() {
      this.debouncedSearch()
    },
    
    postsFilter() {
      this.resetPostsPagination()
    },
    
    // 监听设置变化
    darkMode(newValue) {
      this.applyTheme(newValue)
    },
    
    language(newValue) {
      this.changeLanguage(newValue)
    }
  },
  
  methods: {
    // =================== 用户信息相关方法 ===================
    async fetchUserInfo() {
      this.userLoading = true
      this.userError = null
      
      try {
        const response = await fetch(`/api/users/${this.userId}`)
        if (!response.ok) throw new Error('获取用户信息失败')
        this.userInfo = await response.json()
      } catch (error) {
        this.userError = error.message
      } finally {
        this.userLoading = false
      }
    },
    
    editUserInfo() {
      // 编辑用户信息逻辑
      console.log('编辑用户信息')
    },
    
    // =================== 文章相关方法 ===================
    async fetchPosts() {
      this.postsLoading = true
      
      try {
        const response = await fetch(`/api/users/${this.userId}/posts?page=${this.postsPage}&limit=${this.postsPerPage}`)
        const data = await response.json()
        
        if (this.postsPage === 1) {
          this.posts = data.posts
        } else {
          this.posts = [...this.posts, ...data.posts]
        }
        
        this.hasMorePosts = data.hasMore
      } catch (error) {
        console.error('获取文章失败:', error)
      } finally {
        this.postsLoading = false
      }
    },
    
    loadMorePosts() {
      this.postsPage++
      this.fetchPosts()
    },
    
    resetPostsPagination() {
      this.postsPage = 1
      this.fetchPosts()
    },
    
    debouncedSearch: debounce(function() {
      this.resetPostsPagination()
    }, 300),
    
    // =================== 收藏相关方法 ===================
    async fetchFavorites() {
      this.favoritesLoading = true
      
      try {
        const response = await fetch(`/api/users/${this.userId}/favorites`)
        this.favorites = await response.json()
      } catch (error) {
        console.error('获取收藏失败:', error)
      } finally {
        this.favoritesLoading = false
      }
    },
    
    async removeFavorite(favoriteId) {
      try {
        await fetch(`/api/favorites/${favoriteId}`, { method: 'DELETE' })
        this.favorites = this.favorites.filter(f => f.id !== favoriteId)
      } catch (error) {
        console.error('取消收藏失败:', error)
      }
    },
    
    favoritesPrevPage() {
      if (this.favoritesPage > 1) {
        this.favoritesPage--
      }
    },
    
    favoritesNextPage() {
      if (this.hasMoreFavorites) {
        this.favoritesPage++
      }
    },
    
    // =================== 设置相关方法 ===================
    async updateSettings() {
      const settings = {
        emailNotifications: this.emailNotifications,
        darkMode: this.darkMode,
        language: this.language
      }
      
      try {
        await fetch(`/api/users/${this.userId}/settings`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(settings)
        })
      } catch (error) {
        console.error('保存设置失败:', error)
      }
    },
    
    applyTheme(isDark) {
      document.body.classList.toggle('dark-theme', isDark)
    },
    
    changeLanguage(lang) {
      // 切换语言逻辑
      console.log('切换语言到:', lang)
    },
    
    // =================== 统计相关方法 ===================
    async fetchStats() {
      this.statsLoading = true
      
      try {
        const response = await fetch(`/api/users/${this.userId}/stats`)
        this.stats = await response.json()
        this.$nextTick(() => {
          this.renderChart()
        })
      } catch (error) {
        console.error('获取统计失败:', error)
      } finally {
        this.statsLoading = false
      }
    },
    
    renderChart() {
      if (!this.stats || !this.$refs.chartCanvas) return
      
      const ctx = this.$refs.chartCanvas.getContext('2d')
      // 绘制图表逻辑...
    },
    
    startStatsPolling() {
      this.statsTimer = setInterval(() => {
        this.fetchStats()
      }, 30000) // 每30秒更新一次
    },
    
    stopStatsPolling() {
      if (this.statsTimer) {
        clearInterval(this.statsTimer)
        this.statsTimer = null
      }
    },
    
    // =================== 工具方法 ===================
    formatDate(date) {
      return new Date(date).toLocaleDateString('zh-CN')
    }
  },
  
  created() {
    // 自动保存草稿
    this.autoSaveTimer = setInterval(() => {
      this.autosaveDraft()
    }, 10000)
  },
  
  mounted() {
    this.startStatsPolling()
  },
  
  beforeUnmount() {
    this.stopStatsPolling()
    if (this.autoSaveTimer) {
      clearInterval(this.autoSaveTimer)
    }
  }
}

// 工具函数需要单独定义
function debounce(func, wait) {
  let timeout
  return function executedFunction(...args) {
    const later = () => {
      clearTimeout(timeout)
      func(...args)
    }
    clearTimeout(timeout)
    timeout = setTimeout(later, wait)
  }
}
</script>
```

### Composition API 实现（逻辑清晰，模块化）

```javascript
<template>
  <!-- 模板部分相同，这里省略 -->
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

// ===================== 用户信息模块 =====================
function useUserInfo(userId) {
  const userInfo = ref(null)
  const userLoading = ref(false)
  const userError = ref(null)
  
  const fetchUserInfo = async () => {
    userLoading.value = true
    userError.value = null
    
    try {
      const response = await fetch(`/api/users/${userId.value}`)
      if (!response.ok) throw new Error('获取用户信息失败')
      userInfo.value = await response.json()
    } catch (error) {
      userError.value = error.message
    } finally {
      userLoading.value = false
    }
  }
  
  const editUserInfo = () => {
    console.log('编辑用户信息')
  }
  
  // 监听userId变化
  watch(userId, (newId) => {
    if (newId) fetchUserInfo()
  }, { immediate: true })
  
  return {
    userInfo,
    userLoading,
    userError,
    fetchUserInfo,
    editUserInfo
  }
}

// ===================== 文章模块 =====================
function usePosts(userId) {
  const posts = ref([])
  const postsLoading = ref(false)
  const postsSearchQuery = ref('')
  const postsFilter = ref('')
  const postsPage = ref(1)
  const postsPerPage = 10
  const hasMorePosts = ref(true)
  
  // 过滤后的文章
  const filteredPosts = computed(() => {
    let filtered = posts.value
    
    if (postsSearchQuery.value) {
      filtered = filtered.filter(post => 
        post.title.toLowerCase().includes(postsSearchQuery.value.toLowerCase())
      )
    }
    
    if (postsFilter.value) {
      filtered = filtered.filter(post => post.status === postsFilter.value)
    }
    
    return filtered
  })
  
  const postsCount = computed(() => filteredPosts.value.length)
  
  const fetchPosts = async () => {
    postsLoading.value = true
    
    try {
      const response = await fetch(`/api/users/${userId.value}/posts?page=${postsPage.value}&limit=${postsPerPage}`)
      const data = await response.json()
      
      if (postsPage.value === 1) {
        posts.value = data.posts
      } else {
        posts.value = [...posts.value, ...data.posts]
      }
      
      hasMorePosts.value = data.hasMore
    } catch (error) {
      console.error('获取文章失败:', error)
    } finally {
      postsLoading.value = false
    }
  }
  
  const loadMorePosts = () => {
    postsPage.value++
    fetchPosts()
  }
  
  const resetPostsPagination = () => {
    postsPage.value = 1
    fetchPosts()
  }
  
  // 防抖搜索
  const debouncedSearch = useDebouncedRef(postsSearchQuery, 300)
  watch(debouncedSearch, () => {
    resetPostsPagination()
  })
  
  // 过滤变化时重置分页
  watch(postsFilter, () => {
    resetPostsPagination()
  })
  
  // 监听userId变化
  watch(userId, (newId) => {
    if (newId) {
      postsPage.value = 1
      fetchPosts()
    }
  }, { immediate: true })
  
  return {
    posts,
    postsLoading,
    postsSearchQuery,
    postsFilter,
    filteredPosts,
    postsCount,
    hasMorePosts,
    loadMorePosts,
    resetPostsPagination
  }
}

// ===================== 收藏模块 =====================
function useFavorites(userId) {
  const favorites = ref([])
  const favoritesLoading = ref(false)
  const favoritesPage = ref(1)
  const favoritesPerPage = 5
  
  const paginatedFavorites = computed(() => {
    const start = (favoritesPage.value - 1) * favoritesPerPage
    return favorites.value.slice(start, start + favoritesPerPage)
  })
  
  const favoritesCount = computed(() => favorites.value.length)
  
  const favoritesTotalPages = computed(() => {
    return Math.ceil(favorites.value.length / favoritesPerPage)
  })
  
  const hasMoreFavorites = computed(() => {
    return favoritesPage.value < favoritesTotalPages.value
  })
  
  const fetchFavorites = async () => {
    favoritesLoading.value = true
    
    try {
      const response = await fetch(`/api/users/${userId.value}/favorites`)
      favorites.value = await response.json()
    } catch (error) {
      console.error('获取收藏失败:', error)
    } finally {
      favoritesLoading.value = false
    }
  }
  
  const removeFavorite = async (favoriteId) => {
    try {
      await fetch(`/api/favorites/${favoriteId}`, { method: 'DELETE' })
      favorites.value = favorites.value.filter(f => f.id !== favoriteId)
    } catch (error) {
      console.error('取消收藏失败:', error)
    }
  }
  
  const favoritesPrevPage = () => {
    if (favoritesPage.value > 1) {
      favoritesPage.value--
    }
  }
  
  const favoritesNextPage = () => {
    if (hasMoreFavorites.value) {
      favoritesPage.value++
    }
  }
  
  // 监听userId变化
  watch(userId, (newId) => {
    if (newId) fetchFavorites()
  }, { immediate: true })
  
  return {
    favorites,
    favoritesLoading,
    favoritesPage,
    paginatedFavorites,
    favoritesCount,
    favoritesTotalPages,
    hasMoreFavorites,
    removeFavorite,
    favoritesPrevPage,
    favoritesNextPage
  }
}

// ===================== 设置模块 =====================
function useSettings(userId) {
  const emailNotifications = ref(true)
  const darkMode = ref(false)
  const language = ref('zh')
  
  const updateSettings = async () => {
    const settings = {
      emailNotifications: emailNotifications.value,
      darkMode: darkMode.value,
      language: language.value
    }
    
    try {
      await fetch(`/api/users/${userId.value}/settings`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(settings)
      })
    } catch (error) {
      console.error('保存设置失败:', error)
    }
  }
  
  const applyTheme = (isDark) => {
    document.body.classList.toggle('dark-theme', isDark)
  }
  
  const changeLanguage = (lang) => {
    console.log('切换语言到:', lang)
  }
  
  // 监听设置变化
  watch([emailNotifications, darkMode, language], updateSettings)
  
  // 监听深色模式变化
  watch(darkMode, (newValue) => {
    applyTheme(newValue)
  })
  
  // 监听语言变化
  watch(language, (newValue) => {
    changeLanguage(newValue)
  })
  
  return {
    emailNotifications,
    darkMode,
    language,
    updateSettings
  }
}

// ===================== 统计模块 =====================
function useStats(userId) {
  const stats = ref(null)
  const statsLoading = ref(false)
  const chart = ref(null)
  const chartCanvas = ref(null)
  
  const fetchStats = async () => {
    statsLoading.value = true
    
    try {
      const response = await fetch(`/api/users/${userId.value}/stats`)
      stats.value = await response.json()
      await nextTick()
      renderChart()
    } catch (error) {
      console.error('获取统计失败:', error)
    } finally {
      statsLoading.value = false
    }
  }
  
  const renderChart = () => {
    if (!stats.value || !chartCanvas.value) return
    
    const ctx = chartCanvas.value.getContext('2d')
    // 绘制图表逻辑...
  }
  
  // 定时更新统计
  const { start: startStatsPolling, stop: stopStatsPolling } = useInterval(fetchStats, 30000)
  
  // 监听userId变化
  watch(userId, (newId) => {
    if (newId) fetchStats()
  }, { immediate: true })
  
  return {
    stats,
    statsLoading,
    chartCanvas,
    startStatsPolling,
    stopStatsPolling
  }
}

// ===================== 工具函数 =====================
function useDebouncedRef(value, delay) {
  const debounced = ref(value.value)
  
  watch(value, (newValue) => {
    const timer = setTimeout(() => {
      debounced.value = newValue
    }, delay)
    
    return () => clearTimeout(timer)
  })
  
  return debounced
}

function useInterval(callback, delay) {
  let timer = null
  
  const start = () => {
    if (timer) return
    timer = setInterval(callback, delay)
  }
  
  const stop = () => {
    if (timer) {
      clearInterval(timer)
      timer = null
    }
  }
  
  onUnmounted(() => {
    stop()
  })
  
  return { start, stop }
}

// ===================== 主组件逻辑 =====================
const props = defineProps({
  userId: {
    type: String,
    required: true
  }
})

const userId = toRef(props, 'userId')

// 使用各个功能模块
const userModule = useUserInfo(userId)
const postsModule = usePosts(userId)
const favoritesModule = useFavorites(userId)
const settingsModule = useSettings(userId)
const statsModule = useStats(userId)

// 工具方法
const formatDate = (date) => {
  return new Date(date).toLocaleDateString('zh-CN')
}

// 生命周期
onMounted(() => {
  statsModule.startStatsPolling()
})

// 暴露给模板的数据和方法
const {
  userInfo, userLoading, userError, editUserInfo
} = userModule

const {
  posts, postsLoading, postsSearchQuery, postsFilter,
  filteredPosts, postsCount, hasMorePosts, loadMorePosts
} = postsModule

const {
  favorites, favoritesLoading, favoritesPage, paginatedFavorites,
  favoritesCount, favoritesTotalPages, hasMoreFavorites,
  removeFavorite, favoritesPrevPage, favoritesNextPage
} = favoritesModule

const {
  emailNotifications, darkMode, language
} = settingsModule

const {
  stats, statsLoading, chartCanvas
} = statsModule
</script>
```

## 2. Composition API 的核心优势分析

### 2.1 **逻辑复用和组织**

**Options API的问题：**
```javascript
// 同一个功能的逻辑散布在不同选项中
export default {
  data() {
    return {
      count: 0,        // 计数器数据
      users: [],       // 用户数据
      loading: false   // 用户加载状态
    }
  },
  computed: {
    doubleCount() { return this.count * 2 },    // 计数器计算属性
    userCount() { return this.users.length }    // 用户计算属性
  },
  methods: {
    increment() { this.count++ },               // 计数器方法
    async fetchUsers() {                        // 用户方法
      this.loading = true
      // ...
    }
  },
  mounted() {
    this.fetchUsers()  // 用户初始化
    this.startTimer()  // 计数器初始化
  }
}

// 代码复用困难，需要使用mixin
const counterMixin = {
  data() {
    return { count: 0 }
  },
  methods: {
    increment() { this.count++ }
  }
}

// mixin的问题：命名冲突、来源不清晰
export default {
  mixins: [counterMixin, userMixin, timerMixin]  // 不知道数据来自哪个mixin
}
```

**Composition API的优势：**
```javascript
// 按功能组织，逻辑清晰
function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubleCount = computed(() => count.value * 2)
  const increment = () => count.value++
  
  return { count, doubleCount, increment }
}

function useUsers() {
  const users = ref([])
  const loading = ref(false)
  const userCount = computed(() => users.value.length)
  
  const fetchUsers = async () => {
    loading.value = true
    try {
      const response = await fetch('/api/users')
      users.value = await response.json()
    } finally {
      loading.value = false
    }
  }
  
  return { users, loading, userCount, fetchUsers }
}

// 使用时清晰明了
export default {
  setup() {
    const { count, doubleCount, increment } = useCounter(10)
    const { users, loading, userCount, fetchUsers } = useUsers()
    
    onMounted(() => {
      fetchUsers()
    })
    
    return {
      // 来源清晰，避免命名冲突
      count, doubleCount, increment,
      users, loading, userCount
    }
  }
}
```

### 2.2 **更好的TypeScript支持**

**Options API的TypeScript问题：**
```typescript
// 类型推断困难
export default defineComponent({
  data() {
    return {
      user: null as User | null,  // 需要手动类型断言
      count: 0
    }
  },
  computed: {
    // 返回类型推断不准确
    userInfo(): string {
      return this.user?.name || '未知用户'  // this类型复杂
    }
  },
  methods: {
    // 参数和返回值类型需要手动标注
    async updateUser(userData: Partial<User>): Promise<void> {
      // this的类型推断困难
      if (this.user) {
        Object.assign(this.user, userData)
      }
    }
  }
})
```

**Composition API的TypeScript优势：**
```typescript
interface User {
  id: number
  name: string
  email: string
}

function useUser(initialUser?: User) {
  // 类型推断准确
  const user = ref<User | null>(initialUser || null)
  const loading = ref<boolean>(false)
  
  // 计算属性类型自动推断
  const userName = computed<string>(() => user.value?.name || '未知用户')
  
  // 方法参数和返回值类型清晰
  const updateUser = async (userData: Partial<User>): Promise<void> => {
    if (!user.value) return
    
    loading.value = true
    try {
      const response = await fetch(`/api/users/${user.value.id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData)
      })
      const updatedUser: User = await response.json()
      user.value = updatedUser
    } finally {
      loading.value = false
    }
  }
  
  // 返回值类型自动推断
  return {
    user: readonly(user),  // 只读保护
    loading: readonly(loading),
    userName,
    updateUser
  }
}

// 使用时类型安全
export default defineComponent({
  setup() {
    const { user, loading, userName, updateUser } = useUser()
    
    // TypeScript会提供完整的类型检查和智能提示
    return {
      user,      // Ref<User | null>
      loading,   // Ref<boolean>
      userName,  // ComputedRef<string>
      updateUser // (userData: Partial<User>) => Promise<void>
    }
  }
})
```

### 2.3 **更灵活的逻辑组合**

**Options API的限制：**
```javascript
// 无法条件性地添加功能
export default {
  props: {
    enableChat: Boolean,
    enableNotifications: Boolean
  },
  data() {
    return {
      // 即使不需要聊天功能，也必须定义所有数据
      messages: [],
      notifications: [],
      chatConnected: false,
      unreadCount: 0
    }
  },
  methods: {
    // 所有方法都会被创建，即使用不到
    initChat() {
      if (!this.enableChat) return
      // 聊天初始化
    },
    initNotifications() {
      if (!this.enableNotifications) return
      // 通知初始化
    }
  },
  created() {
    // 需要在这里判断是否启用功能
    if (this.enableChat) {
      this.initChat()
    }
    if (this.enableNotifications) {
      this.initNotifications()
    }
  }
}
```

**Composition API的灵活性：**
```javascript
function useChat() {
  const messages = ref([])
  const connected = ref(false)
  
  const connect = () => {
    // WebSocket连接逻辑
    connected.value = true
  }
  
  const sendMessage = (message) => {
    // 发送消息逻辑
  }
  
  onUnmounted(() => {
    if (connected.value) {
      // 清理连接
    }
  })
  
  return { messages, connected, connect, sendMessage }
}

function useNotifications() {
  const notifications = ref([])
  const unreadCount = computed(() => 
    notifications.value.filter(n => !n.read).length
  )
  
  const markAsRead = (id) => {
    const notification = notifications.value.find(n => n.id === id)
    if (notification) notification.read = true
  }
  
  return { notifications, unreadCount, markAsRead }
}

export default {
  props: {
    enableChat: Boolean,
    enableNotifications: Boolean
  },
  setup(props) {
    const result = {}
    
    // 条件性地启用功能 - 只有需要的功能才会被创建
    if (props.enableChat) {
      const chatFeatures = useChat()
      Object.assign(result, chatFeatures)
      
      onMounted(() => {
        chatFeatures.connect()
      })
    }
    
    if (props.enableNotifications) {
      const notificationFeatures = useNotifications()
      Object.assign(result, notificationFeatures)
    }
    
    return result
  }
}
```

### 2.4 **更好的性能优化**

**Composition API性能优势：**
```javascript
// 1. 更精确的依赖追踪
function useOptimizedComputed() {
  const expensiveData = ref([])
  const filter = ref('')
  const sortBy = ref('name')
  
  // 分别计算，避免不必要的重新计算
  const filteredData = computed(() => {
    console.log('过滤数据') // 只在expensiveData或filter变化时执行
    return expensiveData.value.filter(item => 
      item.name.includes(filter.value)
    )
  })
  
  const sortedData = computed(() => {
    console.log('排序数据') // 只在filteredData或sortBy变化时执行
    return [...filteredData.value].sort((a, b) => 
      a[sortBy.value] > b[sortBy.value] ? 1 : -1
    )
  })
  
  return { expensiveData, filter, sortBy, sortedData }
}

// 2. 条件性的watcher
function useConditionalWatcher(enabled) {
  const data = ref(null)
  
  // 只有在启用时才创建watcher
  if (enabled.value) {
    watch(data, (newValue) => {
      console.log('数据变化:', newValue)
    })
  }
  
  return { data }
}

// 3. 自定义的响应式系统
function useCustomReactivity() {
  // 使用shallowRef优化大对象
  const largeObject = shallowRef({
    items: new Array(10000).fill(0).map((_, i) => ({ id: i, value: i }))
  })
  
  // 手动触发更新
  const updateLargeObject = (newItems) => {
    largeObject.value = { ...largeObject.value, items: newItems }
  }
  
  return { largeObject, updateLargeObject }
}
```

## 3. 何时选择不同的API

### 3.1 **选择Options API的场景**
```javascript
// 简单的组件，逻辑不复杂
export default {
  data() {
    return {
      message: 'Hello World'
    }
  },
  template: '<div>{{ message }}</div>'
}

// 团队熟悉Options API，迁移成本高
// 现有大型项目，风险控制
```

### 3.2 **选择Composition API的场景**
```javascript
// 复杂逻辑需要拆分
// 多个组件需要共享逻辑
// 需要更好的TypeScript支持
// 需要更精细的性能控制
// 新项目，追求代码质量和可维护性
```

## 总结

通过以上详细对比，我们可以看到**Composition API**相比**Options API**的核心优势：

1. **📋 更好的逻辑组织**：按功能分组而非按选项类型分组
2. **🔄 更强的复用能力**：自然的逻辑复用，避免mixin的问题
3. **🎯 更好的TypeScript支持**：完整的类型推断和检查
4. **⚡ 更灵活的组合**：条件性地组合功能，按需创建
5. **🚀 更好的性能控制**：精确的依赖追踪，优化空间更大
6. **📚 更易维护**：相关逻辑聚集在一起，便于理解和修改

这些优势在**大型项目**和**复杂业务场景**中尤为明显，是Vue3推荐使用Composition API的重要原因。