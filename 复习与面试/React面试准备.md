# React面试准备 - 知识点与常考问答

## 📋 目录

1. [React基础概念](#1-react基础概念)
2. [组件与JSX](#2-组件与jsx)
3. [状态管理](#3-状态管理)
4. [React Hooks](#4-react-hooks)
5. [生命周期](#5-生命周期)
6. [事件处理](#6-事件处理)
7. [性能优化](#7-性能优化)
8. [路由相关](#8-路由相关)
9. [状态管理库](#9-状态管理库)
10. [测试相关](#10-测试相关)
11. [工程化与构建](#11-工程化与构建)
12. [高级概念](#12-高级概念)
13. [React 18新特性](#13-react-18新特性)
14. [实战场景题](#14-实战场景题)

---

## 1. React基础概念

### Q1: React是什么？它的主要特点是什么？
**回答要点：**
- React是Facebook开发的用于构建用户界面的JavaScript库
- 主要特点：
  1. **声明式编程**：描述UI应该是什么样，而不是如何操作DOM
  2. **组件化**：将UI拆分成独立、可复用的组件
  3. **虚拟DOM**：通过虚拟DOM提高渲染性能
  4. **单向数据流**：数据从父组件流向子组件
  5. **Learn Once, Write Anywhere**：可以用于Web、移动端(React Native)等

### Q2: 什么是虚拟DOM？它是如何工作的？
**回答要点：**
- 虚拟DOM是真实DOM的JavaScript表示，是一个轻量级的JavaScript对象
- **工作原理：**
  1. 状态改变时，React创建新的虚拟DOM树
  2. 通过Diff算法比较新旧虚拟DOM树的差异
  3. 计算出最小的变更集合
  4. 将变更批量应用到真实DOM上
- **优势：**
  - 减少直接操作DOM，提高性能
  - 批量更新，避免频繁的DOM操作
  - 跨浏览器兼容性
  - 支持服务端渲染

### Q3: React的Diff算法原理是什么？
**回答要点：**
React的Diff算法基于三个假设优化：
1. **不同类型的元素会产生不同的树**
   - 当根节点类型不同时，直接替换整个子树
2. **开发者可以通过key来标识子元素**
   - 使用key来识别哪些子元素在不同渲染中保持稳定
3. **同级比较**
   - 只比较同级节点，不跨级比较

**具体过程：**
- 从根节点开始递归比较
- 节点类型相同：比较属性，递归子节点
- 节点类型不同：删除旧节点，创建新节点
- 列表比较：通过key识别节点的增删改

### Q4: JSX是什么？为什么使用JSX？
**回答要点：**
- JSX是JavaScript的语法扩展，允许在JavaScript中编写类似HTML的语法
- **特点：**
  - 更直观地描述UI结构
  - 编译时转换为React.createElement()调用
  - 支持JavaScript表达式插值
  - 类型安全（配合TypeScript）

**示例对比：**
```javascript
// JSX语法
const element = <h1>Hello, {name}!</h1>;

// 编译后的JavaScript
const element = React.createElement('h1', null, 'Hello, ', name, '!');
```

**使用原因：**
- 提高开发效率和代码可读性
- 与JavaScript紧密集成
- 支持组件化开发
- 工具链支持好

---

## 2. 组件与JSX

### Q5: 函数组件和类组件的区别？
**回答要点：**

**函数组件：**
```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// 或箭头函数
const Welcome = (props) => <h1>Hello, {props.name}</h1>;
```

**类组件：**
```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

**主要区别：**
| 特性 | 函数组件 | 类组件 |
|------|----------|--------|
| 语法 | 更简洁 | 相对复杂 |
| 状态管理 | 使用Hooks | this.state |
| 生命周期 | useEffect等Hooks | 生命周期方法 |
| this绑定 | 无this | 需要绑定this |
| 性能 | 稍好 | 稍差 |
| 推荐使用 | ✅ 推荐 | 不推荐新项目使用 |

### Q6: 如何在组件间进行通信？
**回答要点：**

**1. 父到子 - Props传递**
```javascript
function Parent() {
  return <Child message="Hello from parent" />;
}
function Child({ message }) {
  return <p>{message}</p>;
}
```

**2. 子到父 - 回调函数**
```javascript
function Parent() {
  const handleChildData = (data) => console.log(data);
  return <Child onDataChange={handleChildData} />;
}
function Child({ onDataChange }) {
  return <button onClick={() => onDataChange('data')}>Send</button>;
}
```

**3. 兄弟组件 - 状态提升**
```javascript
function Parent() {
  const [sharedState, setSharedState] = useState('');
  return (
    <>
      <Child1 data={sharedState} onChange={setSharedState} />
      <Child2 data={sharedState} />
    </>
  );
}
```

**4. 跨级组件 - Context API**
```javascript
const DataContext = createContext();
function App() {
  return (
    <DataContext.Provider value="shared data">
      <DeepChild />
    </DataContext.Provider>
  );
}
function DeepChild() {
  const data = useContext(DataContext);
  return <p>{data}</p>;
}
```

### Q7: 什么是高阶组件(HOC)？如何实现？
**回答要点：**
- 高阶组件是参数为组件，返回值为新组件的函数
- 用于组件逻辑复用

**实现示例：**
```javascript
// 基础HOC
function withLoading(WrappedComponent) {
  return function WithLoadingComponent(props) {
    if (props.isLoading) {
      return <div>Loading...</div>;
    }
    return <WrappedComponent {...props} />;
  };
}

// 使用
const EnhancedComponent = withLoading(MyComponent);

// 高级HOC - 带参数
function withAuth(requireRole) {
  return function(WrappedComponent) {
    return function WithAuthComponent(props) {
      const { user } = useContext(AuthContext);
      
      if (!user || user.role !== requireRole) {
        return <div>Access Denied</div>;
      }
      
      return <WrappedComponent {...props} />;
    };
  };
}

// 使用
const AdminComponent = withAuth('admin')(MyComponent);
```

**注意事项：**
- 不要在render方法中使用HOC
- 复制静态方法
- 传递refs需要使用React.forwardRef

---

## 3. 状态管理

### Q8: useState的原理是什么？
**回答要点：**
- useState是React提供的Hook，用于在函数组件中添加状态

**基本用法：**
```javascript
const [state, setState] = useState(initialState);
```

**实现原理：**
1. React内部维护一个hooks链表
2. 每次组件渲染时，按顺序调用hooks
3. useState返回当前状态值和更新函数
4. 调用setState时，触发组件重新渲染

**注意事项：**
```javascript
// 错误：直接修改状态
state.name = 'new name'; // ❌

// 正确：使用setState
setState(prevState => ({
  ...prevState,
  name: 'new name'
})); // ✅

// 函数式更新
setCount(prevCount => prevCount + 1); // ✅

// 惰性初始状态
const [state, setState] = useState(() => {
  return expensiveComputation(props);
});
```

### Q9: useEffect的执行时机和依赖数组的作用？
**回答要点：**

**执行时机：**
- 组件挂载后执行
- 组件更新后执行（如果依赖项发生变化）
- 组件卸载前执行清理函数

**依赖数组的作用：**
```javascript
// 无依赖数组 - 每次渲染都执行
useEffect(() => {
  console.log('每次渲染都执行');
});

// 空依赖数组 - 只在挂载时执行
useEffect(() => {
  console.log('只在挂载时执行');
}, []);

// 有依赖项 - 依赖项变化时执行
useEffect(() => {
  console.log('count变化时执行');
}, [count]);

// 清理函数
useEffect(() => {
  const timer = setInterval(() => {
    setCount(c => c + 1);
  }, 1000);
  
  return () => clearInterval(timer); // 清理函数
}, []);
```

**常见问题和解决方案：**
```javascript
// 问题：依赖项遗漏
useEffect(() => {
  fetchData(userId); // 应该将userId加入依赖
}, []); // ❌ 缺少userId依赖

// 解决
useEffect(() => {
  fetchData(userId);
}, [userId]); // ✅
```

---

## 4. React Hooks

### Q10: 为什么Hooks不能在条件语句中调用？
**回答要点：**
- Hooks的调用顺序必须保持一致，React依靠调用顺序来维护状态

**错误示例：**
```javascript
function MyComponent({ condition }) {
  if (condition) {
    const [state, setState] = useState(0); // ❌ 条件调用
  }
  
  const [name, setName] = useState(''); // 可能导致hooks顺序混乱
}
```

**原因：**
1. React用链表存储hooks
2. 每次渲染时按固定顺序遍历hooks链表
3. 条件调用会导致hooks顺序不一致
4. 造成状态错乱或丢失

**正确做法：**
```javascript
function MyComponent({ condition }) {
  const [state, setState] = useState(condition ? 0 : null); // ✅
  const [name, setName] = useState('');
  
  // 在hooks内部处理条件逻辑
  useEffect(() => {
    if (condition) {
      // 处理条件逻辑
    }
  }, [condition]);
}
```

### Q11: useCallback和useMemo的区别？什么时候使用？
**回答要点：**

**useCallback：**
- 缓存函数引用，避免子组件不必要的重渲染
```javascript
const memoizedCallback = useCallback(
  () => doSomething(a, b),
  [a, b]
);
```

**useMemo：**
- 缓存计算结果，避免昂贵计算的重复执行
```javascript
const memoizedValue = useMemo(
  () => computeExpensiveValue(a, b),
  [a, b]
);
```

**使用场景：**

**useCallback适用于：**
```javascript
function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  // 无useCallback时，每次渲染都会创建新函数
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []); // name变化时，Child不会重渲染
  
  return (
    <div>
      <input value={name} onChange={e => setName(e.target.value)} />
      <Child onClick={handleClick} />
    </div>
  );
}

const Child = React.memo(({ onClick }) => {
  console.log('Child rendered');
  return <button onClick={onClick}>Click</button>;
});
```

**useMemo适用于：**
```javascript
function ExpensiveComponent({ items }) {
  const expensiveValue = useMemo(() => {
    return items.reduce((sum, item) => sum + item.value, 0);
  }, [items]);
  
  return <div>{expensiveValue}</div>;
}
```

### Q12: 如何自定义Hook？有什么最佳实践？
**回答要点：**

**自定义Hook规则：**
- 必须以"use"开头
- 只能在函数组件或其他Hook中调用
- 用于复用状态逻辑，而非状态本身

**实际案例：**

**1. useLocalStorage Hook:**
```javascript
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(`Error reading localStorage key "${key}":`, error);
      return initialValue;
    }
  });

  const setValue = useCallback((value) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error);
    }
  }, [key]);

  return [storedValue, setValue];
}

// 使用
function App() {
  const [name, setName] = useLocalStorage('name', '');
  return (
    <input 
      value={name} 
      onChange={e => setName(e.target.value)} 
    />
  );
}
```

**2. useFetch Hook:**
```javascript
function useFetch(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const abortController = new AbortController();
    
    const fetchData = async () => {
      try {
        setLoading(true);
        setError(null);
        
        const response = await fetch(url, {
          ...options,
          signal: abortController.signal
        });
        
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const result = await response.json();
        setData(result);
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        setLoading(false);
      }
    };

    fetchData();

    return () => abortController.abort();
  }, [url, JSON.stringify(options)]);

  return { data, loading, error };
}

// 使用
function UserProfile({ userId }) {
  const { data, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  return <div>{data?.name}</div>;
}
```

**最佳实践：**
1. 单一职责原则
2. 返回对象而非数组（便于选择性使用）
3. 处理边界情况和错误
4. 添加适当的依赖项
5. 考虑性能优化

---

## 5. 生命周期

### Q13: React类组件的生命周期有哪些？执行顺序是什么？
**回答要点：**

**完整生命周期图：**

**挂载阶段（Mounting）：**
1. `constructor(props)`
2. `static getDerivedStateFromProps(props, state)`
3. `render()`
4. `componentDidMount()`

**更新阶段（Updating）：**
1. `static getDerivedStateFromProps(props, state)`
2. `shouldComponentUpdate(nextProps, nextState)`
3. `render()`
4. `getSnapshotBeforeUpdate(prevProps, prevState)`
5. `componentDidUpdate(prevProps, prevState, snapshot)`

**卸载阶段（Unmounting）：**
1. `componentWillUnmount()`

**错误处理（Error Handling）：**
1. `static getDerivedStateFromError(error)`
2. `componentDidCatch(error, errorInfo)`

**代码示例：**
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    console.log('1. constructor');
  }

  static getDerivedStateFromProps(props, state) {
    console.log('2. getDerivedStateFromProps');
    return null; // 返回对象更新state，或null不更新
  }

  componentDidMount() {
    console.log('4. componentDidMount');
    // 适合：数据获取、订阅事件、启动定时器
  }

  shouldComponentUpdate(nextProps, nextState) {
    console.log('5. shouldComponentUpdate');
    return true; // 返回true继续更新，false跳过更新
  }

  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log('7. getSnapshotBeforeUpdate');
    return null; // 返回值传给componentDidUpdate
  }

  componentDidUpdate(prevProps, prevState, snapshot) {
    console.log('8. componentDidUpdate');
    // 适合：DOM操作、网络请求
  }

  componentWillUnmount() {
    console.log('9. componentWillUnmount');
    // 适合：清理定时器、取消网络请求、清理事件监听
  }

  render() {
    console.log('3/6. render');
    return <div>{this.state.count}</div>;
  }
}
```

### Q14: 如何用Hooks模拟生命周期？
**回答要点：**

**对应关系：**

| 类组件生命周期 | Hooks等价实现 |
|----------------|---------------|
| constructor | useState惰性初始化 |
| componentDidMount | useEffect(fn, []) |
| componentDidUpdate | useEffect(fn, [deps]) |
| componentWillUnmount | useEffect返回清理函数 |
| shouldComponentUpdate | React.memo |
| getDerivedStateFromProps | 在渲染期间更新state |

**实际示例：**

```javascript
// 类组件
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  componentDidMount() {
    document.title = `Count: ${this.state.count}`;
    this.timer = setInterval(() => {
      this.setState(prev => ({ count: prev.count + 1 }));
    }, 1000);
  }

  componentDidUpdate() {
    document.title = `Count: ${this.state.count}`;
  }

  componentWillUnmount() {
    clearInterval(this.timer);
  }

  render() {
    return <div>{this.state.count}</div>;
  }
}

// Hooks等价实现
function MyComponent() {
  // constructor等价
  const [count, setCount] = useState(() => {
    console.log('初始化state');
    return 0;
  });

  // componentDidMount + componentDidUpdate等价
  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  // componentDidMount + componentWillUnmount等价
  useEffect(() => {
    const timer = setInterval(() => {
      setCount(prev => prev + 1);
    }, 1000);

    return () => clearInterval(timer); // componentWillUnmount等价
  }, []); // 空依赖数组 = componentDidMount

  return <div>{count}</div>;
}

// shouldComponentUpdate等价 - React.memo
const OptimizedComponent = React.memo(MyComponent, (prevProps, nextProps) => {
  // 返回true表示props相等，不需要重渲染
  return prevProps.id === nextProps.id;
});
```

**复杂生命周期模拟：**
```javascript
function useLifecycle() {
  const [mounted, setMounted] = useState(false);
  const [updated, setUpdated] = useState(0);

  // componentDidMount
  useEffect(() => {
    setMounted(true);
    console.log('Component mounted');
    
    return () => {
      console.log('Component will unmount');
    };
  }, []);

  // componentDidUpdate
  useEffect(() => {
    if (mounted) {
      setUpdated(prev => prev + 1);
      console.log('Component updated');
    }
  });

  return { mounted, updated };
}
```

---

## 6. 事件处理

### Q15: React事件系统的特点是什么？与原生事件的区别？
**回答要点：**

**React合成事件（SyntheticEvent）特点：**
1. **跨浏览器兼容**：统一了不同浏览器的事件API
2. **事件委托**：所有事件都绑定在根元素上
3. **事件对象统一**：提供统一的事件对象接口
4. **阻止默认行为**：使用`preventDefault()`而不是返回false

**与原生事件的区别：**

| 特性 | React合成事件 | 原生事件 |
|------|---------------|----------|
| 事件绑定 | JSX属性 | addEventListener |
| 事件委托 | 自动委托到根元素 | 绑定到具体元素 |
| 事件对象 | SyntheticEvent | 原生Event对象 |
| 跨浏览器 | 自动处理兼容性 | 需要手动处理 |
| 内存管理 | 事件对象会被复用 | 不会复用 |

**代码示例：**
```javascript
function EventExample() {
  const handleClick = (e) => {
    console.log('事件类型:', e.type); // click
    console.log('目标元素:', e.target); // button元素
    console.log('当前元素:', e.currentTarget); // button元素
    
    // 阻止默认行为
    e.preventDefault();
    
    // 阻止事件冒泡
    e.stopPropagation();
    
    // 访问原生事件对象
    console.log('原生事件:', e.nativeEvent);
  };

  const handleSubmit = (e) => {
    e.preventDefault(); // 阻止表单提交
    console.log('表单提交');
  };

  return (
    <form onSubmit={handleSubmit}>
      <button onClick={handleClick}>点击我</button>
      <button type="submit">提交</button>
    </form>
  );
}
```

**事件委托示例：**
```javascript
// React自动事件委托
function ListComponent() {
  const handleItemClick = (e) => {
    console.log('点击了:', e.target.textContent);
  };

  return (
    <ul onClick={handleItemClick}>
      <li>项目1</li>
      <li>项目2</li>
      <li>项目3</li>
    </ul>
  );
}

// 等价的原生JavaScript实现
document.getElementById('list').addEventListener('click', (e) => {
  if (e.target.tagName === 'LI') {
    console.log('点击了:', e.target.textContent);
  }
});
```

### Q16: 如何正确绑定事件处理函数？性能最优的方式是什么？
**回答要点：**

**不同绑定方式对比：**

**1. 内联箭头函数（不推荐）：**
```javascript
function Component() {
  return (
    <button onClick={() => console.log('clicked')}>
      点击我
    </button>
  );
}
// 问题：每次渲染都会创建新函数，子组件会重渲染
```

**2. 内联函数传参（有条件使用）：**
```javascript
function TodoList({ todos, onToggle }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id} onClick={() => onToggle(todo.id)}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
// 问题：每个li都有不同的函数引用
```

**3. useCallback优化：**
```javascript
function TodoList({ todos, onToggle }) {
  const handleToggle = useCallback((id) => {
    onToggle(id);
  }, [onToggle]);

  return (
    <ul>
      {todos.map(todo => (
        <TodoItem 
          key={todo.id}
          todo={todo}
          onToggle={handleToggle}
        />
      ))}
    </ul>
  );
}

const TodoItem = React.memo(({ todo, onToggle }) => {
  const handleClick = useCallback(() => {
    onToggle(todo.id);
  }, [todo.id, onToggle]);

  return (
    <li onClick={handleClick}>
      {todo.text}
    </li>
  );
});
```

**4. 最佳实践 - 数据属性：**
```javascript
function TodoList({ todos, onToggle }) {
  const handleToggle = useCallback((e) => {
    const id = parseInt(e.currentTarget.dataset.id);
    onToggle(id);
  }, [onToggle]);

  return (
    <ul onClick={handleToggle}>
      {todos.map(todo => (
        <li key={todo.id} data-id={todo.id}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

**性能最优方案总结：**
1. 避免内联函数，使用useCallback缓存
2. 利用事件委托，减少事件监听器数量
3. 使用data属性传递参数
4. 结合React.memo避免不必要的重渲染

---

## 7. 性能优化

### Q17: React有哪些性能优化手段？
**回答要点：**

**1. 减少重渲染：**

**React.memo：**
```javascript
const ExpensiveComponent = React.memo(({ data, onClick }) => {
  console.log('ExpensiveComponent rendered');
  return <div onClick={onClick}>{data.name}</div>;
});

// 自定义比较函数
const CustomComponent = React.memo(({ user, settings }) => {
  return <div>{user.name}</div>;
}, (prevProps, nextProps) => {
  // 返回true表示props相等，不重渲染
  return prevProps.user.id === nextProps.user.id;
});
```

**useMemo和useCallback：**
```javascript
function OptimizedComponent({ items, filter }) {
  // 缓存计算结果
  const filteredItems = useMemo(() => {
    return items.filter(item => item.category === filter);
  }, [items, filter]);

  // 缓存函数引用
  const handleClick = useCallback((id) => {
    console.log('Item clicked:', id);
  }, []);

  return (
    <ul>
      {filteredItems.map(item => (
        <li key={item.id} onClick={() => handleClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
}
```

**2. 代码分割：**
```javascript
// 路由级分割
import { lazy, Suspense } from 'react';

const HomePage = lazy(() => import('./HomePage'));
const AboutPage = lazy(() => import('./AboutPage'));

function App() {
  return (
    <Router>
      <Suspense fallback={<div>Loading...</div>}>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/about" element={<AboutPage />} />
        </Routes>
      </Suspense>
    </Router>
  );
}

// 组件级分割
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function ConditionalRender({ showHeavy }) {
  return (
    <div>
      {showHeavy && (
        <Suspense fallback={<div>Loading heavy component...</div>}>
          <HeavyComponent />
        </Suspense>
      )}
    </div>
  );
}
```

**3. 列表优化：**
```javascript
// 使用正确的key
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}> {/* 使用稳定的唯一标识 */}
          {todo.text}
        </li>
      ))}
    </ul>
  );
}

// 虚拟化长列表
import { FixedSizeList as List } from 'react-window';

function VirtualizedList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );

  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={35}
      width='100%'
    >
      {Row}
    </List>
  );
}
```

**4. 图片优化：**
```javascript
// 图片懒加载
import { lazy, Suspense } from 'react';

function ImageWithLazyLoading({ src, alt }) {
  const [isVisible, setIsVisible] = useState(false);
  const imgRef = useRef();

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        setIsVisible(true);
        observer.disconnect();
      }
    });

    if (imgRef.current) {
      observer.observe(imgRef.current);
    }

    return () => observer.disconnect();
  }, []);

  return (
    <div ref={imgRef}>
      {isVisible ? (
        <img src={src} alt={alt} />
      ) : (
        <div>Loading...</div>
      )}
    </div>
  );
}
```

### Q18: 什么情况下会导致React组件不必要的重渲染？如何避免？
**回答要点：**

**常见导致重渲染的原因：**

**1. 父组件重渲染导致子组件重渲染：**
```javascript
// 问题代码
function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <input value={name} onChange={e => setName(e.target.value)} />
      <ExpensiveChild data="static data" /> {/* count变化时也会重渲染 */}
    </div>
  );
}

// 解决方案
const ExpensiveChild = React.memo(({ data }) => {
  console.log('ExpensiveChild rendered');
  return <div>{data}</div>;
});
```

**2. 内联对象和函数：**
```javascript
// 问题代码
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <Child
      style={{ marginTop: 10 }} // 每次渲染都是新对象
      onClick={() => console.log('clicked')} // 每次渲染都是新函数
      config={{ theme: 'dark' }} // 每次渲染都是新对象
    />
  );
}

// 解决方案
function Parent() {
  const [count, setCount] = useState(0);
  
  const style = useMemo(() => ({ marginTop: 10 }), []);
  const handleClick = useCallback(() => console.log('clicked'), []);
  const config = useMemo(() => ({ theme: 'dark' }), []);

  return (
    <Child
      style={style}
      onClick={handleClick}
      config={config}
    />
  );
}
```

**3. Context值变化：**
```javascript
// 问题代码
function App() {
  const [user, setUser] = useState({ name: 'John' });
  const [theme, setTheme] = useState('light');

  return (
    <UserContext.Provider value={{ user, theme }}> {/* 每次都是新对象 */}
      <Components />
    </UserContext.Provider>
  );
}

// 解决方案
function App() {
  const [user, setUser] = useState({ name: 'John' });
  const [theme, setTheme] = useState('light');
  
  const contextValue = useMemo(() => ({
    user,
    theme
  }), [user, theme]);

  return (
    <UserContext.Provider value={contextValue}>
      <Components />
    </UserContext.Provider>
  );
}
```

**4. 状态结构不合理：**
```javascript
// 问题代码 - 所有字段变化都会导致整个组件重渲染
function UserForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    address: '',
    preferences: {}
  });

  // name变化会导致整个表单重渲染
  return (
    <form>
      <input 
        value={formData.name}
        onChange={e => setFormData(prev => ({ ...prev, name: e.target.value }))}
      />
      <ExpensiveEmailField email={formData.email} />
      <ExpensiveAddressField address={formData.address} />
    </form>
  );
}

// 解决方案 - 状态分离
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [address, setAddress] = useState('');

  return (
    <form>
      <input value={name} onChange={e => setName(e.target.value)} />
      <ExpensiveEmailField email={email} onEmailChange={setEmail} />
      <ExpensiveAddressField address={address} onAddressChange={setAddress} />
    </form>
  );
}
```

---

## 8. 路由相关

### Q19: React Router的工作原理是什么？
**回答要点：**

**核心概念：**
- React Router基于History API实现客户端路由
- 通过监听URL变化来渲染不同组件
- 支持多种路由模式：Browser Router、Hash Router、Memory Router

**基本使用：**
```javascript
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">首页</Link>
        <Link to="/about">关于</Link>
        <Link to="/users">用户</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users" element={<Users />} />
        <Route path="/users/:id" element={<UserProfile />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**工作原理：**
1. **Browser Router**使用HTML5 History API
2. 监听`popstate`事件处理浏览器前进后退
3. Link组件点击时调用`history.pushState()`
4. 路由变化时重新渲染匹配的组件

**核心Hooks：**
```javascript
import { 
  useNavigate, 
  useParams, 
  useLocation, 
  useSearchParams 
} from 'react-router-dom';

function UserProfile() {
  const navigate = useNavigate();
  const { id } = useParams(); // 获取路由参数
  const location = useLocation(); // 获取当前位置信息
  const [searchParams, setSearchParams] = useSearchParams(); // URL参数

  const goBack = () => navigate(-1);
  const goToEdit = () => navigate(`/users/${id}/edit`);
  
  const tab = searchParams.get('tab') || 'profile';
  
  return (
    <div>
      <h1>用户 {id}</h1>
      <p>当前路径: {location.pathname}</p>
      <p>当前标签: {tab}</p>
      <button onClick={goBack}>返回</button>
      <button onClick={goToEdit}>编辑</button>
    </div>
  );
}
```

### Q20: 如何实现路由懒加载和代码分割？
**回答要点：**

**基础懒加载：**
```javascript
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// 懒加载组件
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

function App() {
  return (
    <Routes>
      <Route 
        path="/" 
        element={
          <Suspense fallback={<div>Loading...</div>}>
            <Home />
          </Suspense>
        } 
      />
      <Route 
        path="/about" 
        element={
          <Suspense fallback={<div>Loading...</div>}>
            <About />
          </Suspense>
        } 
      />
    </Routes>
  );
}
```

**高级懒加载 - 预加载：**
```javascript
// 创建路由配置
const routes = [
  {
    path: '/',
    component: lazy(() => import('./pages/Home'))
  },
  {
    path: '/dashboard',
    component: lazy(() => import('./pages/Dashboard'))
  }
];

// 预加载函数
const preloadRoute = (routePath) => {
  const route = routes.find(r => r.path === routePath);
  if (route) {
    // 预加载组件
    route.component();
  }
};

function Navigation() {
  return (
    <nav>
      <Link 
        to="/" 
        onMouseEnter={() => preloadRoute('/')}
      >
        首页
      </Link>
      <Link 
        to="/dashboard"
        onMouseEnter={() => preloadRoute('/dashboard')}
      >
        控制台
      </Link>
    </nav>
  );
}
```

**路由级错误边界：**
```javascript
class RouteErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Route Error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>页面加载失败</h2>
          <button onClick={() => window.location.reload()}>
            刷新页面
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// 使用
function App() {
  return (
    <Routes>
      <Route 
        path="/dashboard/*" 
        element={
          <RouteErrorBoundary>
            <Suspense fallback={<div>Loading...</div>}>
              <Dashboard />
            </Suspense>
          </RouteErrorBoundary>
        } 
      />
    </Routes>
  );
}
```

**Bundle分析和优化：**
```javascript
// 使用webpack-bundle-analyzer分析打包结果
// 安装：npm install --save-dev webpack-bundle-analyzer

// 在package.json中添加脚本
{
  "scripts": {
    "analyze": "npm run build && npx webpack-bundle-analyzer build/static/js/*.js"
  }
}

// 动态导入时添加webpack注释优化
const Dashboard = lazy(() => 
  import(
    /* webpackChunkName: "dashboard" */ 
    './pages/Dashboard'
  )
);

const AdminPanel = lazy(() => 
  import(
    /* webpackChunkName: "admin" */ 
    /* webpackPreload: true */
    './pages/AdminPanel'
  )
);
```

---

## 9. 状态管理库

### Q21: Redux的工作原理是什么？主要概念有哪些？
**回答要点：**

**Redux三大原则：**
1. **单一数据源**：整个应用的state存储在一个store中
2. **State是只读的**：唯一改变state的方法是触发action
3. **使用纯函数来修改**：reducer必须是纯函数

**核心概念：**

**1. Store：**
```javascript
import { createStore } from 'redux';
import rootReducer from './reducers';

const store = createStore(rootReducer);

// 获取当前状态
console.log(store.getState());

// 订阅状态变化
store.subscribe(() => {
  console.log('State changed:', store.getState());
});

// 派发动作
store.dispatch({ type: 'INCREMENT' });
```

**2. Action：**
```javascript
// Action类型常量
const INCREMENT = 'counter/INCREMENT';
const DECREMENT = 'counter/DECREMENT';
const SET_COUNT = 'counter/SET_COUNT';

// Action创建函数
const increment = () => ({
  type: INCREMENT
});

const decrement = () => ({
  type: DECREMENT
});

const setCount = (count) => ({
  type: SET_COUNT,
  payload: count
});

// 异步Action（配合redux-thunk）
const incrementAsync = () => {
  return (dispatch) => {
    setTimeout(() => {
      dispatch(increment());
    }, 1000);
  };
};
```

**3. Reducer：**
```javascript
const initialState = {
  count: 0,
  loading: false
};

function counterReducer(state = initialState, action) {
  switch (action.type) {
    case INCREMENT:
      return {
        ...state,
        count: state.count + 1
      };
    case DECREMENT:
      return {
        ...state,
        count: state.count - 1
      };
    case SET_COUNT:
      return {
        ...state,
        count: action.payload
      };
    default:
      return state;
  }
}

// 组合多个reducer
import { combineReducers } from 'redux';

const rootReducer = combineReducers({
  counter: counterReducer,
  user: userReducer,
  todos: todosReducer
});
```

**4. React-Redux集成：**
```javascript
import { Provider, useSelector, useDispatch } from 'react-redux';

// 根组件
function App() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}

// 使用Redux的组件
function Counter() {
  const count = useSelector(state => state.counter.count);
  const dispatch = useDispatch();

  return (
    <div>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

### Q22: Redux Toolkit相比传统Redux有什么优势？
**回答要点：**

**Redux Toolkit的优势：**
1. **减少样板代码**：自动生成action creators和action types
2. **内置Immer**：可以"直接"修改state，内部使用不可变更新
3. **预配置Store**：包含常用中间件
4. **内置调试工具**：Redux DevTools集成
5. **TypeScript友好**：更好的类型推断

**对比示例：**

**传统Redux：**
```javascript
// actions.js
const INCREMENT = 'counter/INCREMENT';
const DECREMENT = 'counter/DECREMENT';

export const increment = () => ({ type: INCREMENT });
export const decrement = () => ({ type: DECREMENT });

// reducer.js
const initialState = { count: 0 };

export default function counterReducer(state = initialState, action) {
  switch (action.type) {
    case INCREMENT:
      return { ...state, count: state.count + 1 };
    case DECREMENT:
      return { ...state, count: state.count - 1 };
    default:
      return state;
  }
}

// store.js
import { createStore } from 'redux';
import counterReducer from './reducer';

const store = createStore(counterReducer);
```

**Redux Toolkit：**
```javascript
import { createSlice, configureStore } from '@reduxjs/toolkit';

// 创建slice（包含actions和reducer）
const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    increment: (state) => {
      state.count += 1; // 看起来像直接修改，实际是不可变更新
    },
    decrement: (state) => {
      state.count -= 1;
    },
    incrementByAmount: (state, action) => {
      state.count += action.payload;
    }
  }
});

// 自动生成的action creators
export const { increment, decrement, incrementByAmount } = counterSlice.actions;

// 创建store
const store = configureStore({
  reducer: {
    counter: counterSlice.reducer
  }
});
```

**异步逻辑处理 - createAsyncThunk：**
```javascript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

// 异步thunk
export const fetchUserById = createAsyncThunk(
  'users/fetchById',
  async (userId, { rejectWithValue }) => {
    try {
      const response = await fetch(`/api/users/${userId}`);
      if (!response.ok) {
        throw new Error('Failed to fetch user');
      }
      return await response.json();
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: {
    entities: [],
    loading: 'idle',
    error: null
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUserById.pending, (state) => {
        state.loading = 'pending';
        state.error = null;
      })
      .addCase(fetchUserById.fulfilled, (state, action) => {
        state.loading = 'idle';
        state.entities.push(action.payload);
      })
      .addCase(fetchUserById.rejected, (state, action) => {
        state.loading = 'idle';
        state.error = action.payload;
      });
  }
});
```

**RTK Query - 数据获取和缓存：**
```javascript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const postsApi = createApi({
  reducerPath: 'postsApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/',
    prepareHeaders: (headers, { getState }) => {
      const token = getState().auth.token;
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    }
  }),
  tagTypes: ['Post'],
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => 'posts',
      providesTags: ['Post']
    }),
    addPost: builder.mutation({
      query: (post) => ({
        url: 'posts',
        method: 'POST',
        body: post
      }),
      invalidatesTags: ['Post']
    })
  })
});

export const { useGetPostsQuery, useAddPostMutation } = postsApi;

// 使用
function PostsList() {
  const { data: posts, error, isLoading } = useGetPostsQuery();
  const [addPost, { isLoading: isAdding }] = useAddPostMutation();

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      {posts?.map(post => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  );
}
```

---

## 10. 测试相关

### Q23: 如何测试React组件？常用的测试工具有哪些？
**回答要点：**

**常用测试工具：**
1. **Jest**：JavaScript测试框架
2. **React Testing Library**：React组件测试工具
3. **Enzyme**：React组件测试工具（已不推荐）
4. **Cypress/Playwright**：端到端测试

**React Testing Library示例：**
```javascript
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Counter from '../Counter';

// 基础渲染测试
test('renders counter with initial value', () => {
  render(<Counter initialValue={0} />);
  expect(screen.getByText('Count: 0')).toBeInTheDocument();
});

// 用户交互测试
test('increments counter when button is clicked', async () => {
  const user = userEvent.setup();
  render(<Counter initialValue={0} />);
  
  const button = screen.getByRole('button', { name: /increment/i });
  await user.click(button);
  
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});

// 异步操作测试
test('loads user data on mount', async () => {
  // Mock API调用
  global.fetch = jest.fn(() =>
    Promise.resolve({
      json: () => Promise.resolve({ name: 'John Doe' })
    })
  );

  render(<UserProfile userId="123" />);
  
  // 等待异步操作完成
  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
  
  expect(fetch).toHaveBeenCalledWith('/api/users/123');
});
```

### Q24: 如何进行React组件的快照测试？
**回答要点：**

**快照测试概念：**
- 捕获组件渲染输出的快照
- 检测UI的意外变化
- 适合测试组件的渲染结果

**基本用法：**
```javascript
import renderer from 'react-test-renderer';
import Button from '../Button';

test('Button component snapshot', () => {
  const tree = renderer
    .create(<Button variant="primary">Click me</Button>)
    .toJSON();
  expect(tree).toMatchSnapshot();
});

// 使用React Testing Library
import { render } from '@testing-library/react';

test('Button component snapshot with RTL', () => {
  const { container } = render(
    <Button variant="primary">Click me</Button>
  );
  expect(container.firstChild).toMatchSnapshot();
});
```

---

## 11. 工程化与构建

### Q25: Create React App vs Vite vs 自定义配置的区别？
**回答要点：**

**Create React App (CRA)：**
- **优势：**
  - 零配置开箱即用
  - Facebook官方维护
  - 集成度高，稳定性好
  - 支持PWA、TypeScript等
- **劣势：**
  - 构建速度较慢
  - 配置不够灵活
  - bundle体积较大
  - 启动时间长

**Vite：**
- **优势：**
  - 极快的开发服务器启动
  - 基于ES模块的HMR
  - 支持多种框架
  - 现代化的构建工具
  - 插件生态丰富
- **劣势：**
  - 生态相对较新
  - 某些老旧依赖可能不兼容
  - 学习成本

---

## 12. 高级概念

### Q26: 什么是Render Props模式？如何实现？
**回答要点：**

**Render Props定义：**
- 一种在React组件间使用函数prop共享代码的简单技术
- 组件接收一个函数prop，该函数返回React元素

**基本实现：**
```javascript
// Render Props组件
class MouseTracker extends React.Component {
  state = { x: 0, y: 0 };

  handleMouseMove = (event) => {
    this.setState({
      x: event.clientX,
      y: event.clientY
    });
  };

  render() {
    return (
      <div onMouseMove={this.handleMouseMove}>
        {this.props.render(this.state)}
      </div>
    );
  }
}

// 使用
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <div>鼠标位置: ({x}, {y})</div>
      )}
    />
  );
}
```

---

## 13. React 18新特性

### Q27: React 18的并发特性是什么？如何使用？
**回答要点：**

**并发特性概述：**
- React 18引入并发渲染，可以中断、暂停和恢复渲染工作
- 使React能够同时准备多个版本的UI
- 提高应用响应性，特别是在大量更新时

**主要特性：**

**1. 自动批处理（Automatic Batching）：**
```javascript
// React 18中，所有更新都会自动批处理
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // 只触发一次重新渲染
}, 1000);

// 如果需要强制不批处理
import { flushSync } from 'react-dom';

function handleClick() {
  flushSync(() => {
    setCount(c => c + 1); // 立即渲染
  });
  setFlag(f => !f); // 单独渲染
}
```

**2. Transitions：**
```javascript
import { useTransition, startTransition } from 'react';

function SearchResults() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleSearch = (value) => {
    setQuery(value); // 紧急更新，立即响应
    
    startTransition(() => {
      // 非紧急更新，可以被中断
      setResults(searchData(value));
    });
  };

  return (
    <div>
      <input 
        value={query}
        onChange={e => handleSearch(e.target.value)}
        placeholder="搜索..."
      />
      {isPending && <div>搜索中...</div>}
      <SearchResultsList results={results} />
    </div>
  );
}
```

---

## 14. 实战场景题

### Q28: 如何实现一个可复用的Table组件？
**回答要点：**

```javascript
import React, { useMemo, useState, useCallback } from 'react';

// 基础Table组件
function Table({
  data,
  columns,
  loading = false,
  sortable = false,
  selectable = false,
  pagination = null,
  onSort,
  onSelect,
  className = '',
  rowKey = 'id'
}) {
  const [sortConfig, setSortConfig] = useState({ key: '', direction: '' });
  const [selectedRows, setSelectedRows] = useState(new Set());

  // 排序逻辑
  const sortedData = useMemo(() => {
    if (!sortConfig.key) return data;
    
    return [...data].sort((a, b) => {
      const aValue = a[sortConfig.key];
      const bValue = b[sortConfig.key];
      
      if (aValue < bValue) return sortConfig.direction === 'asc' ? -1 : 1;
      if (aValue > bValue) return sortConfig.direction === 'asc' ? 1 : -1;
      return 0;
    });
  }, [data, sortConfig]);

  // 处理排序
  const handleSort = useCallback((key) => {
    if (!sortable) return;
    
    const direction = 
      sortConfig.key === key && sortConfig.direction === 'asc' ? 'desc' : 'asc';
    
    setSortConfig({ key, direction });
    onSort?.(key, direction);
  }, [sortConfig, sortable, onSort]);

  return (
    <div className={`table-container ${className}`}>
      <table className="table">
        <thead>
          <tr>
            {selectable && <th><input type="checkbox" /></th>}
            {columns.map((column) => (
              <th
                key={column.key}
                onClick={() => handleSort(column.key)}
                style={{ width: column.width }}
              >
                {column.title}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {sortedData.map((row) => (
            <tr key={row[rowKey]}>
              {selectable && <td><input type="checkbox" /></td>}
              {columns.map((column) => (
                <td key={`${row[rowKey]}-${column.key}`}>
                  {column.render ? column.render(row[column.key], row) : row[column.key]}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

---

## 总结

这份React面试准备文档涵盖了从基础概念到高级应用的各个方面，包括：

- **基础知识**：React概念、JSX、组件、虚拟DOM
- **核心特性**：Hooks、生命周期、事件处理、状态管理
- **性能优化**：memo、useMemo、useCallback、代码分割
- **生态系统**：路由、状态管理库、测试、工具链
- **高级概念**：渲染模式、错误边界、并发特性
- **实战应用**：复杂组件设计、最佳实践

每个知识点都提供了理论解释和代码示例，帮助深入理解React的工作原理和实际应用。建议：

1. **循序渐进**：从基础概念开始，逐步深入高级特性
2. **实践验证**：运行代码示例，观察实际效果
3. **对比学习**：理解不同方案的优缺点和适用场景
4. **项目实战**：在实际项目中应用所学知识
5. **持续更新**：关注React新版本特性和社区发展

祝面试成功！ 🚀
