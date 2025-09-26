# Next.js面试准备指南

## 目录
1. [Next.js基础概念](#nextjs基础概念)
2. [路由系统](#路由系统)
3. [数据获取策略](#数据获取策略)
4. [渲染模式](#渲染模式)
5. [性能优化](#性能优化)
6. [API Routes](#api-routes)
7. [Next.js 13+ 新特性](#nextjs-13-新特性)
8. [部署和配置](#部署和配置)
9. [状态管理](#状态管理)
10. [综合应用题](#综合应用题)

---

## Next.js基础概念

### Q1: 什么是Next.js？它解决了什么问题？

**答案：**
Next.js是一个基于React的生产级框架，提供了构建现代Web应用所需的所有功能。

**核心特性：**
- **零配置**：开箱即用的开发环境
- **混合渲染**：支持SSR、SSG、ISR等多种渲染模式
- **文件系统路由**：基于文件结构自动生成路由
- **API Routes**：内置API端点支持
- **自动优化**：代码分割、图片优化、字体优化等

**解决的问题：**
1. **SEO问题**：通过服务端渲染改善搜索引擎优化
2. **首屏加载**：减少JavaScript包大小，提升首屏性能
3. **开发效率**：减少配置工作，专注业务逻辑
4. **生产就绪**：内置生产环境优化

**知识链：** React基础 → CSR问题 → SSR解决方案 → Next.js优势

### Q2: Next.js和Create React App的区别是什么？

**答案：**

**Create React App特点：**
```javascript
// CRA - 纯客户端渲染
function App() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    // 客户端获取数据
    fetchData().then(setData);
  }, []);
  
  return <div>{data ? <Content data={data} /> : 'Loading...'}</div>;
}
```

**Next.js特点：**
```javascript
// Next.js - 服务端预渲染
export async function getStaticProps() {
  // 构建时获取数据
  const data = await fetchData();
  return { props: { data } };
}

function Page({ data }) {
  // 页面已包含数据，无需loading
  return <Content data={data} />;
}
```

**对比：**
| 特性 | Create React App | Next.js |
|------|------------------|---------|
| 渲染方式 | 仅客户端渲染(CSR) | 多种渲染模式 |
| SEO | 不友好 | 友好 |
| 首屏性能 | 较慢 | 快 |
| 路由 | 需要React Router | 文件系统路由 |
| API | 需要单独后端 | 内置API Routes |
| 配置 | 需要eject或craco | 零配置 |

**知识链：** React应用架构 → 渲染模式对比 → 框架选择标准

---

## 路由系统

### Q3: Next.js的文件系统路由是如何工作的？

**答案：**

**Pages Router（传统方式）：**
```
pages/
├── index.js          // → /
├── about.js          // → /about
├── blog/
│   ├── index.js      // → /blog
│   └── [slug].js     // → /blog/:slug
├── user/
│   └── [id]/
│       └── profile.js // → /user/:id/profile
└── api/
    └── users.js      // → /api/users
```

**动态路由示例：**
```javascript
// pages/blog/[slug].js
import { useRouter } from 'next/router';

export default function BlogPost() {
  const router = useRouter();
  const { slug } = router.query;
  
  return <div>Post: {slug}</div>;
}

// 预生成路径
export async function getStaticPaths() {
  const posts = await fetchPosts();
  const paths = posts.map(post => ({
    params: { slug: post.slug }
  }));
  
  return {
    paths,
    fallback: false // 或 'blocking' | true
  };
}
```

**App Router（Next.js 13+）：**
```
app/
├── page.js           // → /
├── about/
│   └── page.js       // → /about
├── blog/
│   ├── page.js       // → /blog
│   └── [slug]/
│       └── page.js   // → /blog/:slug
└── user/
    └── [id]/
        └── profile/
            └── page.js // → /user/:id/profile
```

**知识链：** 路由概念 → 文件系统映射 → 动态路由 → 路由参数

### Q4: Next.js中的Link组件和普通a标签有什么区别？

**答案：**

**Link组件优势：**
```javascript
import Link from 'next/link';

// Next.js Link - 客户端导航
<Link href="/about">
  <a>关于我们</a>
</Link>

// Next.js 13+ 简化语法
<Link href="/about">关于我们</Link>

// 普通a标签 - 页面刷新
<a href="/about">关于我们</a>
```

**Link组件特性：**
1. **客户端导航**：无页面刷新，保持应用状态
2. **预加载**：自动预加载链接页面的JavaScript
3. **代码分割**：只加载需要的代码
4. **浏览器历史**：正确处理前进后退

**预加载控制：**
```javascript
// 禁用预加载
<Link href="/heavy-page" prefetch={false}>
  Heavy Page
</Link>

// 程序式导航
import { useRouter } from 'next/router';

function Component() {
  const router = useRouter();
  
  const handleClick = () => {
    router.push('/dashboard');
    // 或 router.replace('/dashboard');
  };
}
```

**知识链：** 传统页面导航 → SPA导航 → Next.js优化 → 用户体验

---

## 数据获取策略

### Q5: getStaticProps、getServerSideProps和getStaticPaths的区别和使用场景？

**答案：**

**1. getStaticProps（静态生成）：**
```javascript
// 构建时执行，生成静态HTML
export async function getStaticProps(context) {
  const data = await fetchData();
  
  return {
    props: { data },
    revalidate: 60 // ISR: 60秒后重新生成
  };
}

// 使用场景：博客文章、产品页面、文档等内容相对静态的页面
```

**2. getServerSideProps（服务端渲染）：**
```javascript
// 每次请求时执行
export async function getServerSideProps(context) {
  const { req, res, params, query } = context;
  const data = await fetchUserSpecificData(context);
  
  return {
    props: { data }
  };
}

// 使用场景：用户dashboard、实时数据、个性化内容
```

**3. getStaticPaths（动态路由预生成）：**
```javascript
// 为动态路由生成所有可能的路径
export async function getStaticPaths() {
  const posts = await fetchAllPosts();
  const paths = posts.map(post => ({
    params: { id: post.id.toString() }
  }));
  
  return {
    paths,
    fallback: 'blocking' // false | true | 'blocking'
  };
}

// 必须配合getStaticProps使用
export async function getStaticProps({ params }) {
  const post = await fetchPost(params.id);
  return { props: { post } };
}
```

**fallback选项说明：**
- **false**：未预生成的路径返回404
- **true**：显示fallback页面，后台生成真实页面
- **'blocking'**：等待页面生成完成后返回

**对比表：**
| 方法 | 执行时机 | 适用场景 | 性能 |
|------|----------|----------|------|
| getStaticProps | 构建时 | 静态内容 | 最佳 |
| getServerSideProps | 请求时 | 动态内容 | 中等 |
| getStaticPaths | 构建时 | 动态路由 | 最佳 |

**知识链：** 数据获取需求 → 渲染时机 → 性能考虑 → 缓存策略

### Q6: 什么是ISR（增量静态再生）？如何实现？

**答案：**

**ISR概念：**
增量静态再生允许你在构建后更新静态页面，结合了静态生成的性能优势和服务端渲染的灵活性。

**实现方式：**
```javascript
export async function getStaticProps() {
  const data = await fetchData();
  
  return {
    props: { data },
    // 60秒后页面过期，下次访问时重新生成
    revalidate: 60
  };
}

// 按需重新验证
export default function handler(req, res) {
  // 验证请求来源
  if (req.query.secret !== process.env.REVALIDATE_TOKEN) {
    return res.status(401).json({ message: 'Invalid token' });
  }
  
  try {
    // 重新生成特定页面
    await res.revalidate('/posts/1');
    return res.json({ revalidated: true });
  } catch (err) {
    return res.status(500).send('Error revalidating');
  }
}
```

**ISR工作流程：**
1. **首次构建**：生成静态页面
2. **用户访问**：返回缓存的静态页面
3. **过期检查**：检查revalidate时间
4. **后台重生**：在后台重新生成页面
5. **缓存更新**：更新CDN缓存

**使用场景：**
- **电商产品页**：价格和库存需要定期更新
- **新闻网站**：文章内容相对稳定但需要及时更新
- **博客系统**：文章发布后需要立即更新

**知识链：** 静态生成限制 → 动态更新需求 → ISR解决方案 → 缓存策略

---

## 渲染模式

### Q7: Next.js支持哪些渲染模式？各自的优缺点是什么？

**答案：**

**1. 静态生成（SSG）：**
```javascript
// 构建时预渲染
export async function getStaticProps() {
  return {
    props: {
      data: await fetchData()
    }
  };
}
```

**优点：**
- 性能最佳（CDN缓存）
- SEO友好
- 服务器负载低

**缺点：**
- 内容更新不及时
- 构建时间随页面数增加

**2. 服务端渲染（SSR）：**
```javascript
// 请求时渲染
export async function getServerSideProps() {
  return {
    props: {
      data: await fetchDynamicData()
    }
  };
}
```

**优点：**
- 内容始终最新
- SEO友好
- 首屏快速显示

**缺点：**
- 服务器负载高
- TTFB（首字节时间）较长

**3. 增量静态再生（ISR）：**
```javascript
export async function getStaticProps() {
  return {
    props: { data: await fetchData() },
    revalidate: 60 // 结合SSG和动态更新
  };
}
```

**优点：**
- 兼具SSG性能和SSR灵活性
- 按需更新
- 降低服务器负载

**缺点：**
- 复杂度较高
- 缓存策略需要仔细设计

**4. 客户端渲染（CSR）：**
```javascript
function Page() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetchData().then(setData);
  }, []);
  
  return data ? <Content data={data} /> : <Loading />;
}
```

**优点：**
- 交互性强
- 服务器压力小
- 适合复杂应用

**缺点：**
- SEO不友好
- 首屏加载慢
- 依赖JavaScript

**选择标准：**
```javascript
// 内容更新频率决策树
if (内容几乎不变) {
  return 'SSG';
} else if (内容需要实时更新) {
  return 'SSR';
} else if (内容定期更新) {
  return 'ISR';
} else if (用户交互为主) {
  return 'CSR';
}
```

**知识链：** Web渲染演进 → 各模式特点 → 业务场景匹配 → 性能权衡

### Q8: 如何在Next.js中实现混合渲染？

**答案：**

**页面级别混合：**
```javascript
// pages/dashboard.js - SSR用户数据
export async function getServerSideProps({ req }) {
  const user = await getUserFromToken(req);
  return { props: { user } };
}

// pages/products.js - SSG产品列表  
export async function getStaticProps() {
  const products = await fetchProducts();
  return { 
    props: { products },
    revalidate: 3600 // ISR每小时更新
  };
}

// pages/blog/[slug].js - SSG博客文章
export async function getStaticProps({ params }) {
  const post = await fetchPost(params.slug);
  return { props: { post } };
}
```

**组件级别混合：**
```javascript
// 页面框架使用SSR，内容区域使用CSR
function Dashboard({ user }) {
  return (
    <Layout user={user}> {/* SSR渲染的用户信息 */}
      <UserStats userId={user.id} /> {/* CSR动态加载统计 */}
      <RecentActivity /> {/* CSR实时数据 */}
    </Layout>
  );
}

// CSR组件
function UserStats({ userId }) {
  const { data, error } = useSWR(`/api/stats/${userId}`, fetcher);
  
  if (error) return <div>加载失败</div>;
  if (!data) return <div>加载中...</div>;
  
  return <StatsDisplay data={data} />;
}
```

**条件渲染：**
```javascript
function ProductPage({ product, isBot }) {
  if (isBot) {
    // 搜索引擎爬虫：返回完整的SSR内容
    return <FullProductInfo product={product} />;
  }
  
  // 普通用户：基础SSR + 动态CSR
  return (
    <div>
      <ProductBasicInfo product={product} />
      <ProductReviews productId={product.id} /> {/* CSR加载评论 */}
      <RecommendedProducts /> {/* CSR推荐商品 */}
    </div>
  );
}

export async function getServerSideProps({ req }) {
  const userAgent = req.headers['user-agent'];
  const isBot = /bot|crawler|spider/i.test(userAgent);
  
  return {
    props: {
      product: await fetchProduct(),
      isBot
    }
  };
}
```

**知识链：** 渲染模式理解 → 业务需求分析 → 混合策略设计 → 性能优化

---

## 性能优化

### Q9: Next.js有哪些内置的性能优化特性？

**答案：**

**1. 自动代码分割：**
```javascript
// 页面级别自动分割
import dynamic from 'next/dynamic';

// 组件级别动态导入
const DynamicComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <p>Loading...</p>,
  ssr: false // 禁用服务端渲染
});

// 条件加载
const Chart = dynamic(() => import('./Chart'), {
  ssr: false
});

function Dashboard() {
  const [showChart, setShowChart] = useState(false);
  
  return (
    <div>
      <button onClick={() => setShowChart(true)}>显示图表</button>
      {showChart && <Chart />}
    </div>
  );
}
```

**2. 图片优化：**
```javascript
import Image from 'next/image';

// 自动优化：WebP格式、响应式、懒加载
<Image
  src="/hero.jpg"
  alt="Hero Image"
  width={800}
  height={600}
  priority // 关键图片优先加载
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,..."
/>

// 响应式图片
<Image
  src="/responsive.jpg"
  alt="Responsive"
  fill
  sizes="(max-width: 768px) 100vw, 50vw"
/>
```

**3. 字体优化：**
```javascript
// next.config.js
module.exports = {
  optimizeFonts: true, // 自动优化Google Fonts
};

// 本地字体优化
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
});

export default function MyApp({ Component, pageProps }) {
  return (
    <main className={inter.className}>
      <Component {...pageProps} />
    </main>
  );
}
```

**4. Bundle分析和优化：**
```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  webpack: (config, { isServer }) => {
    // 自定义webpack配置
    if (!isServer) {
      config.optimization.splitChunks.cacheGroups = {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      };
    }
    return config;
  },
});

// package.json
{
  "scripts": {
    "analyze": "ANALYZE=true npm run build"
  }
}
```

**5. 预加载和预获取：**
```javascript
import Link from 'next/link';
import { useRouter } from 'next/router';

// Link自动预加载
<Link href="/important-page" prefetch>
  重要页面
</Link>

// 程序式预加载
function Component() {
  const router = useRouter();
  
  useEffect(() => {
    router.prefetch('/dashboard');
  }, [router]);
}

// 资源提示
import Head from 'next/head';

<Head>
  <link rel="preload" href="/critical.css" as="style" />
  <link rel="prefetch" href="/next-page.js" />
  <link rel="preconnect" href="https://api.example.com" />
</Head>
```

**知识链：** 性能问题识别 → 内置优化特性 → 配置和使用 → 效果监控

### Q10: 如何优化Next.js应用的Core Web Vitals？

**答案：**

**1. LCP（Largest Contentful Paint）优化：**
```javascript
// 优化最大内容绘制
import Image from 'next/image';

function Hero() {
  return (
    <Image
      src="/hero-image.jpg"
      alt="Hero"
      width={1200}
      height={600}
      priority // 关键！主要内容优先加载
      sizes="100vw"
    />
  );
}

// 预加载关键资源
<Head>
  <link
    rel="preload"
    href="/hero-image.jpg"
    as="image"
  />
  <link
    rel="preload"
    href="/critical-font.woff2"
    as="font"
    type="font/woff2"
    crossOrigin=""
  />
</Head>
```

**2. FID（First Input Delay）优化：**
```javascript
// 代码分割减少主线程阻塞
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  ssr: false,
  loading: () => <Skeleton />
});

// 延迟非关键JavaScript
function App() {
  useEffect(() => {
    // 延迟加载非关键功能
    setTimeout(() => {
      import('./analytics').then(({ init }) => init());
    }, 1000);
  }, []);
}

// 使用Web Workers处理重计算
useEffect(() => {
  if (typeof Worker !== 'undefined') {
    const worker = new Worker('/heavy-computation.js');
    worker.postMessage(data);
    worker.onmessage = (e) => setResult(e.data);
  }
}, [data]);
```

**3. CLS（Cumulative Layout Shift）优化：**
```javascript
// 为图片指定尺寸
<Image
  src="/content.jpg"
  alt="Content"
  width={400}
  height={300}
  placeholder="blur"
  blurDataURL="..." // 防止布局偏移
/>

// 为动态内容预留空间
.skeleton {
  height: 200px; /* 预留实际内容高度 */
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  animation: shimmer 1.5s infinite;
}

// 避免在现有内容上方插入内容
function NewsList() {
  const [news, setNews] = useState([]);
  
  // 错误：在顶部插入新内容
  // setNews([newItem, ...news]);
  
  // 正确：在底部添加或使用固定高度容器
  setNews([...news, newItem]);
}
```

**4. 性能监控：**
```javascript
// _app.js - 添加性能监控
export function reportWebVitals(metric) {
  // 发送到分析服务
  if (metric.label === 'web-vital') {
    gtag('event', metric.name, {
      value: Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
      event_label: metric.id,
      non_interaction: true,
    });
  }
}

// 使用Next.js内置的Web Vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

**5. 性能预算：**
```javascript
// next.config.js
module.exports = {
  webpack: (config, { isServer }) => {
    if (!isServer) {
      // 设置性能预算
      config.performance = {
        maxAssetSize: 250000,
        maxEntrypointSize: 250000,
      };
    }
    return config;
  },
};

// 使用lighthouse CI
// .lighthouserc.js
module.exports = {
  ci: {
    collect: {
      url: ['http://localhost:3000'],
      numberOfRuns: 3,
    },
    assert: {
      assertions: {
        'categories:performance': ['error', { minScore: 0.9 }],
        'categories:accessibility': ['error', { minScore: 0.9 }],
      },
    },
  },
};
```

**知识链：** Web Vitals概念 → 指标优化策略 → 监控和测量 → 持续改进

---

## API Routes

### Q11: Next.js的API Routes是如何工作的？有什么优势？

**答案：**

**基本用法：**
```javascript
// pages/api/users.js
export default function handler(req, res) {
  const { method } = req;
  
  switch (method) {
    case 'GET':
      // 获取用户列表
      const users = await getUsers();
      res.status(200).json(users);
      break;
      
    case 'POST':
      // 创建新用户
      const newUser = await createUser(req.body);
      res.status(201).json(newUser);
      break;
      
    default:
      res.setHeader('Allow', ['GET', 'POST']);
      res.status(405).end(`Method ${method} Not Allowed`);
  }
}
```

**动态API路由：**
```javascript
// pages/api/users/[id].js
export default async function handler(req, res) {
  const { id } = req.query;
  
  try {
    const user = await getUserById(id);
    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }
    res.status(200).json(user);
  } catch (error) {
    res.status(500).json({ message: 'Internal server error' });
  }
}

// pages/api/posts/[...slug].js - 捕获所有路由
// 匹配 /api/posts/a, /api/posts/a/b, /api/posts/a/b/c
export default function handler(req, res) {
  const { slug } = req.query; // slug是数组
  // slug = ['a', 'b', 'c'] for /api/posts/a/b/c
}
```

**中间件模式：**
```javascript
// lib/middleware.js
export function withAuth(handler) {
  return async (req, res) => {
    const token = req.headers.authorization;
    
    if (!token) {
      return res.status(401).json({ message: 'Unauthorized' });
    }
    
    try {
      const user = await verifyToken(token);
      req.user = user;
      return handler(req, res);
    } catch (error) {
      return res.status(401).json({ message: 'Invalid token' });
    }
  };
}

// pages/api/protected.js
import { withAuth } from '../../lib/middleware';

async function handler(req, res) {
  // req.user 可用
  res.json({ message: `Hello, ${req.user.name}` });
}

export default withAuth(handler);
```

**错误处理和验证：**
```javascript
import Joi from 'joi';

const userSchema = Joi.object({
  name: Joi.string().required(),
  email: Joi.string().email().required(),
});

export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ message: 'Method not allowed' });
  }
  
  try {
    // 验证请求数据
    const { error, value } = userSchema.validate(req.body);
    if (error) {
      return res.status(400).json({ 
        message: 'Validation error',
        details: error.details 
      });
    }
    
    // 处理业务逻辑
    const user = await createUser(value);
    res.status(201).json(user);
    
  } catch (error) {
    console.error('API Error:', error);
    res.status(500).json({ message: 'Internal server error' });
  }
}
```

**优势：**
1. **全栈开发**：前后端在同一项目中
2. **无需CORS**：同域请求，无跨域问题
3. **TypeScript支持**：类型安全的API开发
4. **部署简单**：与前端一起部署
5. **开发效率**：热重载、统一工具链

**知识链：** 前后端分离 → 全栈需求 → API Routes方案 → 开发效率提升

---

## Next.js 13+ 新特性

### Q12: App Router相比Pages Router有什么改进？

**答案：**

**目录结构对比：**
```
// Pages Router (旧)
pages/
├── index.js
├── about.js
├── blog/
│   ├── index.js
│   └── [slug].js
└── _app.js

// App Router (新)
app/
├── page.js
├── layout.js
├── about/
│   └── page.js
├── blog/
│   ├── page.js
│   └── [slug]/
│       └── page.js
└── globals.css
```

**嵌套布局：**
```javascript
// app/layout.js - 根布局
export default function RootLayout({ children }) {
  return (
    <html lang="zh">
      <body>
        <header>全站导航</header>
        {children}
        <footer>版权信息</footer>
      </body>
    </html>
  );
}

// app/blog/layout.js - 博客布局
export default function BlogLayout({ children }) {
  return (
    <div className="blog-container">
      <aside>博客侧边栏</aside>
      <main>{children}</main>
    </div>
  );
}

// app/blog/page.js - 博客首页
export default function BlogPage() {
  return <h1>博客首页</h1>;
}
```

**服务器组件和客户端组件：**
```javascript
// 服务器组件（默认）
async function ServerComponent() {
  const data = await fetchData(); // 在服务器执行
  return <div>{data.title}</div>;
}

// 客户端组件
'use client';
import { useState } from 'react';

function ClientComponent() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      点击次数: {count}
    </button>
  );
}

// 混合使用
function MixedPage() {
  return (
    <div>
      <ServerComponent /> {/* 服务器渲染 */}
      <ClientComponent /> {/* 客户端交互 */}
    </div>
  );
}
```

**数据获取改进：**
```javascript
// Pages Router
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data } };
}

// App Router - 直接在组件中
async function Page() {
  const data = await fetchData(); // 自动缓存
  return <div>{data.title}</div>;
}

// 缓存控制
async function PageWithCache() {
  const data = await fetch('https://api.example.com/data', {
    cache: 'force-cache', // 'no-store' | 'reload'
    next: { revalidate: 60 } // ISR
  });
  return <div>{data.title}</div>;
}
```

**Loading和Error状态：**
```javascript
// app/blog/loading.js
export default function Loading() {
  return <div>加载中...</div>;
}

// app/blog/error.js
'use client';
export default function Error({ error, reset }) {
  return (
    <div>
      <h2>出错了！</h2>
      <button onClick={() => reset()}>重试</button>
    </div>
  );
}

// app/blog/not-found.js
export default function NotFound() {
  return <h2>页面未找到</h2>;
}
```

**改进总结：**
1. **更好的布局系统**：嵌套布局、布局持久化
2. **服务器组件**：零JavaScript发送到客户端
3. **简化的数据获取**：组件内直接获取数据
4. **更好的开发体验**：内置loading、error状态
5. **性能提升**：更细粒度的代码分割

**知识链：** Pages Router限制 → App Router设计 → 新特性优势 → 迁移策略

### Q13: 什么是React Server Components？如何在Next.js中使用？

**答案：**

**Server Components概念：**
React Server Components是在服务器上运行的组件，可以直接访问数据库、文件系统等服务器资源，并且不会将JavaScript发送到客户端。

**基本使用：**
```javascript
// app/posts/page.js - 服务器组件（默认）
async function PostsPage() {
  // 直接在服务器访问数据库
  const posts = await db.post.findMany({
    include: { author: true }
  });
  
  return (
    <div>
      {posts.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>作者：{post.author.name}</p>
          <p>{post.content}</p>
        </article>
      ))}
    </div>
  );
}
```

**客户端组件：**
```javascript
// components/LikeButton.js
'use client'; // 标记为客户端组件

import { useState } from 'react';

export default function LikeButton({ postId, initialLikes }) {
  const [likes, setLikes] = useState(initialLikes);
  
  const handleLike = async () => {
    const response = await fetch(`/api/posts/${postId}/like`, {
      method: 'POST'
    });
    const data = await response.json();
    setLikes(data.likes);
  };
  
  return (
    <button onClick={handleLike}>
      ❤️ {likes}
    </button>
  );
}
```

**组合使用：**
```javascript
// app/posts/[id]/page.js
async function PostPage({ params }) {
  // 服务器组件获取数据
  const post = await getPost(params.id);
  const comments = await getComments(params.id);
  
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      
      {/* 客户端组件处理交互 */}
      <LikeButton postId={post.id} initialLikes={post.likes} />
      
      <section>
        <h3>评论</h3>
        {comments.map(comment => (
          <div key={comment.id}>{comment.text}</div>
        ))}
        
        {/* 客户端组件处理表单 */}
        <CommentForm postId={post.id} />
      </section>
    </article>
  );
}
```

**数据流和边界：**
```javascript
// 服务器组件可以渲染客户端组件
function ServerComponent() {
  return (
    <div>
      <ClientComponent data={serverData} />
    </div>
  );
}

// 客户端组件不能直接渲染服务器组件
// 但可以通过children prop接收
'use client';
function ClientComponent({ children }) {
  return (
    <div className="client-wrapper">
      {children} {/* 可以是服务器组件 */}
    </div>
  );
}

// 正确的组合方式
function Page() {
  return (
    <ClientComponent>
      <ServerComponent /> {/* 作为children传递 */}
    </ClientComponent>
  );
}
```

**优势和限制：**

**优势：**
- **零JavaScript**：服务器组件不发送JS到客户端
- **直接数据访问**：可以直接访问数据库、文件系统
- **更好的SEO**：内容在服务器渲染
- **安全性**：敏感逻辑在服务器执行

**限制：**
- **无状态**：不能使用useState、useEffect等
- **无事件处理**：不能处理onClick等事件
- **无浏览器API**：不能访问localStorage、window等

**最佳实践：**
```javascript
// 服务器组件负责数据获取和静态内容
async function ProductList() {
  const products = await fetchProducts();
  
  return (
    <div>
      {products.map(product => (
        <ProductCard 
          key={product.id}
          product={product}
        />
      ))}
    </div>
  );
}

// 客户端组件负责交互
'use client';
function ProductCard({ product }) {
  const [isLiked, setIsLiked] = useState(false);
  
  return (
    <div>
      <h3>{product.name}</h3>
      <p>{product.price}</p>
      <button onClick={() => setIsLiked(!isLiked)}>
        {isLiked ? '❤️' : '🤍'}
      </button>
    </div>
  );
}
```

**知识链：** 传统React组件 → 服务器渲染需求 → Server Components → 性能优化

---

## 部署和配置

### Q14: Next.js应用有哪些部署方式？各自的特点是什么？

**答案：**

**1. Vercel部署（推荐）：**
```javascript
// vercel.json配置
{
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/next"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    }
  ]
}

// 环境变量配置
// .env.local
NEXT_PUBLIC_API_URL=https://api.example.com
DATABASE_URL=postgresql://...

// 部署命令
npm i -g vercel
vercel --prod
```

**2. 静态导出：**
```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export',
  trailingSlash: true,
  images: {
    unoptimized: true // 静态导出需要
  }
}

module.exports = nextConfig

// 构建静态文件
npm run build
// 生成out/目录，可部署到任何静态托管服务
```

**3. Docker部署：**
```dockerfile
# Dockerfile
FROM node:18-alpine AS base

# 安装依赖
FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

# 构建应用
FROM base AS builder
WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN npm run build

# 运行镜像
FROM base AS runner
WORKDIR /app
ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]
```

**4. 自定义服务器：**
```javascript
// server.js
const { createServer } = require('http');
const { parse } = require('url');
const next = require('next');

const dev = process.env.NODE_ENV !== 'production';
const app = next({ dev });
const handle = app.getRequestHandler();

app.prepare().then(() => {
  createServer(async (req, res) => {
    try {
      const parsedUrl = parse(req.url, true);
      const { pathname, query } = parsedUrl;

      // 自定义路由处理
      if (pathname === '/health') {
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ status: 'ok' }));
        return;
      }

      await handle(req, res, parsedUrl);
    } catch (err) {
      console.error('Error occurred handling', req.url, err);
      res.statusCode = 500;
      res.end('internal server error');
    }
  }).listen(3000, (err) => {
    if (err) throw err;
    console.log('> Ready on http://localhost:3000');
  });
});
```

**5. Serverless部署：**
```javascript
// next.config.js
module.exports = {
  target: 'experimental-serverless-trace'
};

// AWS Lambda部署
// serverless.yml
service: nextjs-app

provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1

plugins:
  - serverless-nextjs-plugin

custom:
  nextjs:
    nextConfigDir: ./
```

**部署对比：**
| 部署方式 | 优点 | 缺点 | 适用场景 |
|----------|------|------|----------|
| Vercel | 零配置、全球CDN、自动优化 | 供应商锁定 | 中小型项目 |
| 静态导出 | 简单、便宜、高性能 | 功能受限 | 纯静态网站 |
| Docker | 环境一致、易扩展 | 配置复杂 | 企业级应用 |
| 自定义服务器 | 完全控制 | 维护成本高 | 特殊需求 |
| Serverless | 按需付费、自动扩缩 | 冷启动延迟 | 不定期访问 |

**知识链：** 应用部署需求 → 部署方案选择 → 配置和优化 → 监控维护

---

## 状态管理

### Q15: 在Next.js中如何选择和实现状态管理方案？

**答案：**

**1. 内置React状态：**
```javascript
// 简单组件状态
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}

// Context API全局状态
const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// _app.js
export default function App({ Component, pageProps }) {
  return (
    <ThemeProvider>
      <Component {...pageProps} />
    </ThemeProvider>
  );
}
```

**2. Zustand（轻量级）：**
```javascript
// store/useStore.js
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useStore = create(
  persist(
    (set, get) => ({
      user: null,
      cart: [],
      
      setUser: (user) => set({ user }),
      
      addToCart: (product) => set((state) => ({
        cart: [...state.cart, product]
      })),
      
      removeFromCart: (productId) => set((state) => ({
        cart: state.cart.filter(item => item.id !== productId)
      })),
      
      getTotalPrice: () => {
        const { cart } = get();
        return cart.reduce((total, item) => total + item.price, 0);
      }
    }),
    {
      name: 'app-storage',
      partialize: (state) => ({ cart: state.cart }) // 只持久化cart
    }
  )
);

// 组件中使用
function ShoppingCart() {
  const { cart, addToCart, removeFromCart, getTotalPrice } = useStore();
  
  return (
    <div>
      {cart.map(item => (
        <div key={item.id}>
          {item.name} - ${item.price}
          <button onClick={() => removeFromCart(item.id)}>删除</button>
        </div>
      ))}
      <p>总价: ${getTotalPrice()}</p>
    </div>
  );
}
```

**3. Redux Toolkit：**
```javascript
// store/store.js
import { configureStore } from '@reduxjs/toolkit';
import userSlice from './userSlice';
import cartSlice from './cartSlice';

export const store = configureStore({
  reducer: {
    user: userSlice,
    cart: cartSlice,
  },
});

// store/userSlice.js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const loginUser = createAsyncThunk(
  'user/login',
  async (credentials) => {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify(credentials),
    });
    return response.json();
  }
);

const userSlice = createSlice({
  name: 'user',
  initialState: {
    data: null,
    loading: false,
    error: null,
  },
  reducers: {
    logout: (state) => {
      state.data = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(loginUser.pending, (state) => {
        state.loading = true;
      })
      .addCase(loginUser.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(loginUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});

export const { logout } = userSlice.actions;
export default userSlice.reducer;

// _app.js
import { Provider } from 'react-redux';
import { store } from '../store/store';

export default function App({ Component, pageProps }) {
  return (
    <Provider store={store}>
      <Component {...pageProps} />
    </Provider>
  );
}
```

**4. SWR数据获取：**
```javascript
// hooks/useUser.js
import useSWR from 'swr';

const fetcher = (url) => fetch(url).then((res) => res.json());

export function useUser() {
  const { data, error, mutate } = useSWR('/api/user', fetcher);
  
  return {
    user: data,
    isLoading: !error && !data,
    isError: error,
    mutate
  };
}

// 组件中使用
function Profile() {
  const { user, isLoading, isError } = useUser();
  
  if (isLoading) return <div>Loading...</div>;
  if (isError) return <div>Failed to load</div>;
  
  return <div>Hello, {user.name}</div>;
}

// 全局配置
// _app.js
import { SWRConfig } from 'swr';

export default function App({ Component, pageProps }) {
  return (
    <SWRConfig
      value={{
        refreshInterval: 3000,
        fetcher: (resource, init) => 
          fetch(resource, init).then(res => res.json())
      }}
    >
      <Component {...pageProps} />
    </SWRConfig>
  );
}
```

**选择指南：**
```javascript
// 决策树
function chooseStateManagement(requirements) {
  if (requirements.complexity === 'simple') {
    return 'useState + useContext';
  }
  
  if (requirements.dataFetching === 'primary') {
    return 'SWR or React Query';
  }
  
  if (requirements.teamSize === 'large' && requirements.complexity === 'high') {
    return 'Redux Toolkit';
  }
  
  if (requirements.bundle === 'small' && requirements.complexity === 'medium') {
    return 'Zustand';
  }
  
  return 'Context API';
}
```

**知识链：** 状态管理需求 → 方案对比 → 实现选择 → 最佳实践

---

## 综合应用题

### Q16: 设计一个Next.js电商网站的架构，包括首页、商品列表、商品详情、购物车和用户中心

**答案：**

**项目结构设计：**
```
ecommerce-next/
├── app/                    # App Router
│   ├── layout.js          # 根布局
│   ├── page.js            # 首页
│   ├── products/
│   │   ├── page.js        # 商品列表
│   │   ├── [id]/
│   │   │   └── page.js    # 商品详情
│   │   └── loading.js
│   ├── cart/
│   │   └── page.js        # 购物车
│   ├── user/
│   │   ├── profile/
│   │   │   └── page.js    # 用户资料
│   │   └── orders/
│   │       └── page.js    # 订单历史
│   └── api/
│       ├── products/
│       ├── cart/
│       └── user/
├── components/
│   ├── ui/               # 基础UI组件
│   ├── layout/          # 布局组件
│   └── features/        # 功能组件
├── lib/
│   ├── db.js           # 数据库连接
│   ├── auth.js         # 认证逻辑
│   └── utils.js        # 工具函数
└── store/              # 状态管理
    ├── cartSlice.js
    └── userSlice.js
```

**1. 首页实现（SSG + ISR）：**
```javascript
// app/page.js
import { Suspense } from 'react';
import HeroSection from '@/components/HeroSection';
import FeaturedProducts from '@/components/FeaturedProducts';
import CategoryGrid from '@/components/CategoryGrid';

export default async function HomePage() {
  // 并行获取数据
  const [featuredProducts, categories] = await Promise.all([
    getFeaturedProducts(),
    getCategories()
  ]);

  return (
    <main>
      <HeroSection />
      
      <Suspense fallback={<ProductsSkeleton />}>
        <FeaturedProducts products={featuredProducts} />
      </Suspense>
      
      <CategoryGrid categories={categories} />
    </main>
  );
}

// 静态生成 + ISR
export async function generateMetadata() {
  return {
    title: '首页 - 电商网站',
    description: '发现最新最热的商品'
  };
}
```

**2. 商品列表（SSG + 客户端筛选）：**
```javascript
// app/products/page.js
import ProductGrid from '@/components/ProductGrid';
import ProductFilters from '@/components/ProductFilters';

export default async function ProductsPage({ searchParams }) {
  const products = await getProducts({
    category: searchParams.category,
    page: searchParams.page || 1
  });

  return (
    <div className="container mx-auto px-4">
      <div className="flex gap-8">
        <aside className="w-64">
          <ProductFilters />
        </aside>
        
        <main className="flex-1">
          <ProductGrid products={products} />
        </main>
      </div>
    </div>
  );
}

// components/ProductFilters.js
'use client';
import { useRouter, useSearchParams } from 'next/navigation';

export default function ProductFilters() {
  const router = useRouter();
  const searchParams = useSearchParams();

  const handleFilterChange = (key, value) => {
    const params = new URLSearchParams(searchParams);
    if (value) {
      params.set(key, value);
    } else {
      params.delete(key);
    }
    router.push(`/products?${params.toString()}`);
  };

  return (
    <div className="space-y-4">
      <FilterSection
        title="分类"
        options={categories}
        onChange={(value) => handleFilterChange('category', value)}
      />
      <FilterSection
        title="价格"
        options={priceRanges}
        onChange={(value) => handleFilterChange('price', value)}
      />
    </div>
  );
}
```

**3. 商品详情（SSG + 动态路由）：**
```javascript
// app/products/[id]/page.js
import { notFound } from 'next/navigation';
import ProductImages from '@/components/ProductImages';
import ProductInfo from '@/components/ProductInfo';
import ProductReviews from '@/components/ProductReviews';
import AddToCartButton from '@/components/AddToCartButton';

export default async function ProductPage({ params }) {
  const product = await getProduct(params.id);
  
  if (!product) {
    notFound();
  }

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
        <ProductImages images={product.images} />
        
        <div>
          <ProductInfo product={product} />
          <AddToCartButton product={product} />
        </div>
      </div>
      
      <div className="mt-12">
        <ProductReviews productId={product.id} />
      </div>
    </div>
  );
}

// 生成静态路径
export async function generateStaticParams() {
  const products = await getProductIds();
  
  return products.map((product) => ({
    id: product.id.toString(),
  }));
}

// SEO元数据
export async function generateMetadata({ params }) {
  const product = await getProduct(params.id);
  
  return {
    title: product.name,
    description: product.description,
    openGraph: {
      images: [product.images[0]],
    },
  };
}
```

**4. 购物车实现：**
```javascript
// store/cartSlice.js
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useCartStore = create(
  persist(
    (set, get) => ({
      items: [],
      
      addItem: (product) => set((state) => {
        const existingItem = state.items.find(item => item.id === product.id);
        if (existingItem) {
          return {
            items: state.items.map(item =>
              item.id === product.id
                ? { ...item, quantity: item.quantity + 1 }
                : item
            )
          };
        }
        return {
          items: [...state.items, { ...product, quantity: 1 }]
        };
      }),
      
      removeItem: (productId) => set((state) => ({
        items: state.items.filter(item => item.id !== productId)
      })),
      
      updateQuantity: (productId, quantity) => set((state) => ({
        items: state.items.map(item =>
          item.id === productId ? { ...item, quantity } : item
        )
      })),
      
      getTotalPrice: () => {
        const { items } = get();
        return items.reduce((total, item) => total + (item.price * item.quantity), 0);
      },
      
      getItemCount: () => {
        const { items } = get();
        return items.reduce((count, item) => count + item.quantity, 0);
      }
    }),
    {
      name: 'cart-storage',
    }
  )
);

// components/AddToCartButton.js
'use client';
import { useCartStore } from '@/store/cartStore';

export default function AddToCartButton({ product }) {
  const addItem = useCartStore((state) => state.addItem);
  
  const handleAddToCart = () => {
    addItem(product);
    // 显示成功提示
    toast.success('商品已添加到购物车');
  };
  
  return (
    <button
      onClick={handleAddToCart}
      className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700"
    >
      添加到购物车
    </button>
  );
}

// app/cart/page.js
'use client';
import { useCartStore } from '@/store/cartStore';
import CartItem from '@/components/CartItem';

export default function CartPage() {
  const { items, getTotalPrice } = useCartStore();
  
  if (items.length === 0) {
    return (
      <div className="container mx-auto px-4 py-8 text-center">
        <h1 className="text-2xl mb-4">购物车为空</h1>
        <Link href="/products">继续购物</Link>
      </div>
    );
  }
  
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">购物车</h1>
      
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2">
          {items.map(item => (
            <CartItem key={item.id} item={item} />
          ))}
        </div>
        
        <div className="bg-gray-50 p-6 rounded-lg h-fit">
          <h2 className="text-xl font-semibold mb-4">订单摘要</h2>
          <div className="space-y-2 mb-4">
            <div className="flex justify-between">
              <span>小计</span>
              <span>¥{getTotalPrice()}</span>
            </div>
            <div className="flex justify-between">
              <span>运费</span>
              <span>免费</span>
            </div>
          </div>
          <div className="border-t pt-2 mb-4">
            <div className="flex justify-between font-semibold">
              <span>总计</span>
              <span>¥{getTotalPrice()}</span>
            </div>
          </div>
          <button className="w-full bg-green-600 text-white py-3 rounded-lg">
            结算
          </button>
        </div>
      </div>
    </div>
  );
}
```

**5. 用户认证和中心：**
```javascript
// lib/auth.js
import { NextAuthOptions } from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';

export const authOptions: NextAuthOptions = {
  providers: [
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' }
      },
      async authorize(credentials) {
        const user = await validateUser(credentials);
        return user ? { id: user.id, email: user.email, name: user.name } : null;
      }
    })
  ],
  pages: {
    signIn: '/auth/signin',
  },
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.id;
      return session;
    }
  }
};

// app/user/profile/page.js
import { getServerSession } from 'next-auth';
import { redirect } from 'next/navigation';
import { authOptions } from '@/lib/auth';

export default async function ProfilePage() {
  const session = await getServerSession(authOptions);
  
  if (!session) {
    redirect('/auth/signin');
  }
  
  const user = await getUserProfile(session.user.id);
  
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">个人资料</h1>
      <ProfileForm user={user} />
    </div>
  );
}
```

**6. API设计：**
```javascript
// app/api/products/route.js
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const category = searchParams.get('category');
  const page = parseInt(searchParams.get('page') || '1');
  const limit = parseInt(searchParams.get('limit') || '12');
  
  try {
    const products = await getProducts({
      category,
      page,
      limit
    });
    
    return NextResponse.json(products);
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to fetch products' },
      { status: 500 }
    );
  }
}

// app/api/cart/route.js
export async function POST(request: NextRequest) {
  const session = await getServerSession(authOptions);
  
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const { productId, quantity } = await request.json();
  
  try {
    await addToCart(session.user.id, productId, quantity);
    return NextResponse.json({ success: true });
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to add to cart' },
      { status: 500 }
    );
  }
}
```

**架构特点：**
1. **性能优化**：首页SSG+ISR，商品详情预生成，图片优化
2. **用户体验**：客户端状态管理，乐观更新，加载状态
3. **SEO友好**：服务端渲染，动态元数据，结构化数据
4. **可扩展性**：模块化组件，类型安全，错误边界
5. **安全性**：认证授权，输入验证，CSRF保护

**知识链：** 业务需求分析 → 架构设计 → 技术选型 → 实现方案 → 性能优化

---

## 总结

这份Next.js面试准备指南全面覆盖了Next.js开发的核心概念和实际应用。每个知识点都包含：

1. **概念解释**：清晰的原理阐述
2. **代码示例**：实际可运行的代码
3. **对比分析**：与其他方案的区别
4. **最佳实践**：生产环境的建议
5. **知识链路**：学习路径指导

**复习重点：**
- 理解Next.js的核心价值和解决的问题
- 掌握不同渲染模式的使用场景
- 熟悉App Router的新特性和优势
- 了解性能优化的策略和工具
- 能够设计完整的应用架构

**面试技巧：**
- 结合实际项目经验回答问题
- 强调性能和用户体验的考虑
- 展示对新技术的学习和应用能力
- 准备技术选型的理由和权衡
- 关注业务价值和解决方案的完整性
