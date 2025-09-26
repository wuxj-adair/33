### ORM

 ORM（Object Relational Mapping），对象关系映射，即用操作对象的方式操作数据库。

#### Prisma

##### 介绍

常用的 ORM : [Prisma](https://link.juejin.cn/?target=https%3A%2F%2Fwww.prisma.io%2Fdocs%2Form)

优势：直观的数据模型、自动化迁移、类型安全、自动补全。

`schema.prisma`文件（Prisma 自定义的一种文件格式）中定义数据模型

![image.png](./assets/52ff3d18e19e411792c3b999a58d1fa1tplv-k3u1fbpfcp-jj-mark1512000q75.webp)

其中`model Post` 映射了数据库中的 Post 表，id、title、content、published 映射了表中的字段，字段后面的 Int、String 等表示字段类型，再后面的 @id、@default，这些是属性。

Prisma 的主要组成部分: **Prisma Client**、**Prisma Migrate**、**Prisma Studio** 

Prisma Client: 操作数据库
Prisma Migrate: Prisma 的迁移系统 

比如当你在 `schema.prisma`更改了数据模型，命令行运行 `npx prisma migrate dev`，prisma 就会根据你定义的数据模型，修改数据库。

 Prisma Studio，这是 Prisma 提供的查看和编辑数据库数据的 GUI 工具。开启方式是在命令行运行 `npx prisma studio`，它会打开一个网页，展示数据库中的数据

##### 使用

###### 1. 创建文件

下载依赖：

```javascript
npm install prisma --save-dev
```

安装后运行：

```javascript
npx prisma init
```

这一步会：

1. 创建一个 `prisma`文件夹，其中包含一个 `schema.prisma`文件，这就是定义数据模型的地方
2. 创建一个`.env`文件，用于定义环境变量（如数据库地址）

###### 2. 连接 MySQL 数据库

修改 `prisma/schema.prisma`

修改 `.env` 中的 `DATABASE_URL`

MySQL GUI 工具，右键直接建立一个名为 `maxi_tech_data_center` 的数据库

###### 3. 定义数据模型

数据模型与数据库保持一致。有两种方式使其保持一致：

1. 手动修改数据模型，然后运行 `npx prisma migrate dev`修改数据库，使其保持一致

    Prisma schema 同步数据库的过程，就被称之为 **migration**。每次迁移，都会生成一个迁移文件，存放在 `prisma/migrations`下。

2. 手动修改数据库，然后运行 `npx prisma db pull`修改数据模型，使其保持一致
   在 某个表添加字段，然后运行 `npx prisma db pull`，Prisma 会自动在 `prisma/schema.prisma` 中同步该字段
   这个从数据库推导出 Prisma schema 的过程就叫做 **Introspection**，即“内省”，指通过检查数据库的结构和元数据来了解数据库本身的特性和信息。
   不过注意使用 `npx prisma db pull`的时候，还要再搭配使用 `prisma generate`更新 Prisma Client 后，你才能正确的通过 Prisma Client 操作数据库

## 从 Pages Router 到 App Router

现在你打开使用 `create-next-app` 创建的项目，你会发现默认并没有 `pages` 这个目录。查看 `packages.json`中的 Next.js 版本，如果版本号大于 `13.4`，那就对了！从 v13.4 起，App Router 正式进入稳定化阶段，App Router 功能更强、性能更好、代码组织更灵活，以后就让我们使用新的路由模式吧！

Pages Router ：`pages` 目录的所有 js 文件都会被当成路由文件，这就导致比如组件不能写在 `pages` 目录下，这就不符合开发者的使用习惯。（当然 Pages Router 还有很多其他的问题，只不过目前我们介绍的内容还太少，为了不增加大家的理解成本，就不多说了）

App Route：

每个文件夹都代表一个对应到 URL 片段的路由片段。创建嵌套的路由，只需要创建嵌套的文件夹。举个例子，app/dashboard/settings`目录对应的路由地址就是 `/dashboard/settings`。
那如何保证这个路由可以被访问呢？你需要创建一个特殊的名为 `page.js` 的文件。这是一种约定或者规范。

### Layouts

布局是指多个页面共享的 UI。在导航的时候，布局会保留状态、保持可交互性并且不会重新渲染，比如用来实现后台管理系统的侧边导航栏。

antd ConfigProvider 使用 React 的 [context](https://facebook.github.io/react/docs/context.html) 特性，只需在应用外围包裹一次即可全局生效。

React 的 `Context` 是一种在组件树中共享数据的方法，而不必显式地逐层传递属性。它允许你在组件树中的任何位置读取和修改共享的数据。`Context` 提供了一个全局的共享状态，使得组件可以独立于其直接父组件来访问数据。

`ConfigProvider` 通常是 `Context` 的一个包装组件，用于向子组件提供特定的配置或状态。它通常包含 `Context.Provider`，这允许 `Context` 的值在组件树中向下传递。

### 示例：

1.**创建 Context**

```jsx
import React, { createContext, useContext } from 'react';

const ConfigContext = createContext(defaultConfig);
```

2.**使用 `ConfigProvider` 包裹组件树**

```jsx
function ConfigProvider({ children, config }) {
  return (
    <ConfigContext.Provider value={config}>
      {children}
    </ConfigContext.Provider>
  );
}
```

3.**在组件中使用 `ConfigContext`**

```jsx
function SomeComponent() {
  const config = useContext(ConfigContext);
  // 使用 config 数据
}
```

### 使用场景：

- 当需要在组件树中共享配置信息时，如主题设置、语言选择、API 密钥等。
- 当需要在多个嵌套组件中传递共享状态时，而不必显式地逐层传递属性。

### 优点：

- 简化代码：不再需要在每个层次都传递相同的属性。
- 更好的性能：避免在父组件树中深度复制属性。
- 更好的组织：将共享的状态和配置放在组件树的一个位置，使得代码更容易理解和维护。

### 缺点：

- 可能会导致代码难以理解和追踪，特别是在大型项目中。
- 过度使用 `Context` 可能导致状态管理的混乱，因为它允许你在组件树中的任何位置读取和修改状态。

### 注意事项：

- 仅在必要时使用 `Context`，而不是将其作为传递所有属性的通用工具。
- 使用 `Context` 时，确保你的应用程序具有良好的状态管理，并且你的状态更新是可控的。
- 在使用 `Context` 时，要特别小心不要在组件树中意外地读取或修改状态，这可能会导致意外的副作用。

Layout

- `Layout`：布局容器，其下可嵌套 `Header` `Sider` `Content` `Footer` 或 `Layout` 本身，可以放在任何父容器中。
- `Header`：顶部布局，自带默认样式，其下可嵌套任何元素，只能放在 `Layout` 中。
- `Sider`：侧边栏，自带默认样式及基本功能，其下可嵌套任何元素，只能放在 `Layout` 中。
- `Content`：内容部分，自带默认样式，其下可嵌套任何元素，只能放在 `Layout` 中。
- `Footer`：底部布局，自带默认样式，其下可嵌套任何元素，只能放在 `Layout` 中。

zustand useStore

```ts
import { create } from 'zustand';

interface ThemeStore {
  darkMode: boolean;
  toggleDarkMode: () => void;
}

export const useThemeStore = create<ThemeStore>((set) => ({
  darkMode: false,
  toggleDarkMode: () => set((state) => ({ darkMode: !state.darkMode })),
}));
```

在 `create` 函数中，我们传入了一个函数，这个函数接受一个 `set` 函数作为参数。`set` 函数用于更新状态。

在 `toggleDarkMode` 方法中，我们使用 `set` 函数来更新 `darkMode` 的值。`set` 函数接受一个函数作为参数，这个函数会接收到当前的状态，并返回一个新的状态。在这个例子中，我们返回了一个新的对象，其中的 `darkMode` 属性是原状态的反转。

最后，我们导出了这个 `useThemeStore` Hook，这样我们就可以在其他的 React 组件中使用它，来获取和设置 `darkMode`的状态，以及调用`toggleDarkMode` 方法。



`React.FC` 和 `export default function FormPage() {...}` 两者都是创建 React 组件的方式，但它们的用法和场景有所不同。

### `React.FC`

`React.FC` 是 `React.FunctionComponent` 的缩写，用于定义一个函数组件。在 TypeScript 中，`React.FC` 是一个类型别名，代表一个带有 props 参数的函数，返回一个 React 元素。它可以帮助你定义组件的 props 类型，并提供类型检查。

例如，你定义的 `TabContent` 组件使用了 `React.FC<TabContentProps>`，这意味着该组件的 props 类型是 `TabContentProps`，这有助于在组件中保持正确的 props 类型。

```tsx
const TabContent: React.FC<TabContentProps> = ({ tabKey, children }) => {
  // ...
};
```

### `export default function FormPage() {...}`

这种方式定义了一个函数组件，并将其默认导出。

使用场景

1. **`React.FC`**：当你需要定义一个具有明确 props 类型的函数组件时，可以使用 `React.FC`。这样可以帮助你更好地控制组件的输入和输出，并提供类型检查。
2. **`export default function FormPage() {...}`**：当你只想简单地定义一个函数组件，可以使用这种方式。

### 两者的区别

- `React.FC` 提供了一种定义函数组件的方式，并允许你定义 props 的类型。
- `export default function FormPage() {...}` 只是一种定义和导出函数组件的方式，但没有提供 props 的类型定义。

tsconfig.json

```json
 "incremental": true,
```

“增量编译”是编译器优化技术之一，尤其是在像TypeScript这样的大型项目中，它可以帮助提高编译速度。

当启用增量编译时，TypeScript编译器会记住之前的编译状态，并在下一次编译时只编译自上次编译以来发生更改的部分，而不是整个项目。这意味着如果项目很大，那么编译速度会更快，因为编译器不需要重新编译整个项目，而只需要重新编译那些发生更改的部分。

`incremental`被设置为`true`，当您更改并保存文件时，TypeScript编译器只会编译那些发生更改的文件，而不是整个项目。这可以极大地提高编译速度，特别是在大型项目中。

```json
"moduleResolution": "bundler",
```

`moduleResolution` 的 `"bundler"` 和 `"node"` 值之间的主要区别在于它们如何处理模块解析。

1. **"node"**:
   - 当设置为 `"node"`，TypeScript 会使用 Node.js 的模块解析策略。
   - 这意味着 TypeScript 会查找 `node_modules` 目录，并且使用 `package.json` 中的 `main` 属性来确定入口点。
   - 当你使用 Node.js 运行时（如使用 `node` 命令运行你的代码）时，这通常是最合适的设置。
2. **"bundler"**:
   - 当设置为 `"bundler"`，TypeScript 会使用一种与 bundlers（如 Webpack、Rollup 等）更兼容的模块解析策略。
   - 这样做可能允许你使用不同的模块格式（如 ES 模块），或者根据不同的配置或条件来解析模块。
   - 这对于与 bundlers 一起使用的项目可能更有用，因为 bundlers 通常需要特殊的模块解析策略。

在大多数情况下，如果你的项目是为了在 Node.js 环境中运行，并且你打算使用 Node.js 的模块解析策略，那么 `"node"` 可能是最合适的选择。但是，如果你的项目是为了在浏览器中运行，或者你打算使用 bundlers 来打包和优化你的代码，那么 `"bundler"` 可能更合适。

总的来说，`moduleResolution` 的值应根据你的项目需求来选择，以确保 TypeScript 能够正确地解析和引用你的模块。



