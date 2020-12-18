> 基于 webpack 5 新特征实现
# 弃用功能
## 语法弃用
require.include已被废弃，使用时默认会发出警告。
可以通过 Rule.parser.requireInclude 将行为改为允许、废弃或禁用。

## 不再为 Node.js 模块 自动引用 Polyfills 
在早期，webpack 的目的是为了让大多数的 Node.js 模块运行在浏览器中，但如今模块的格局已经发生了变化，现在许多模块主要是为前端而编写。webpack <= 4 的版本中提供了许多 Node.js 核心模块的 polyfills，一旦某个模块引用了任何一个核心模块（如 cypto 模块），webpack 就会自动引用这些 polyfills。
尽管这会使得使用为 Node.js 编写模块变得容易，但它在构建时给 bundle 附加了庞大的 polyfills。在大部分情况下，这些 polyfills 并非必须。
从 webpack 5 开始不再自动填充这些 polyfills，而会专注于前端模块兼容。目标是提高 web 平台的兼容性。
迁移：
* 尽量使用浏览器兼容的模块。
* 可以手动为 Node.js 核心模块添加 polyfill。错误提示会告诉你如何实现。
* Package 作者：在 package.json 中添加 browser 字段，使 package 与前端兼容。为浏览器提供其他的实现/dependencies。



