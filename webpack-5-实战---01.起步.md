 > 本系列文章主要 由浅入深 介绍如利用 webpack 5、babel、sass、postcss、webapck-chain 等模块、库实现生产项目构建的实战

## 🧳 目录
+ [webpack 5 实战 01.起步](https://github.com/efoxTeam/webpack-5-practice/wiki/webpack-5-%E5%AE%9E%E6%88%98---01.%E8%B5%B7%E6%AD%A5) - webpack5 构建如果 从0到1 实现 js构建
+ [webpack 5 实战 02.特征](https://github.com/efoxTeam/webpack-5-practice/wiki/webpack-5-%E5%AE%9E%E6%88%98-02.%E7%89%B9%E5%BE%81) - 基于 webpack 5 新特征实现编译
+ [webpack 5 实战 03.拓展](https://github.com/efoxTeam/webpack-5-practice/wiki/webpack-5-%E5%AE%9E%E6%88%98-03.%E6%8B%93%E5%B1%95) - 基于现有的体系 如何插拔式实现 vue react svelte 等编译
+ [webpack 5 实战 04.组合](https://github.com/efoxTeam/webpack-5-practice/wiki/webpack-5-%E5%AE%9E%E6%88%98-04.%E7%BB%84%E5%90%88) - 如果封装成 cli,统一构建环境
 
## 📋 结构
```
.
├── commitlint.config.js [代码提交规范]
├── package.json [包依赖]
├── postcss.config.js [postcss 独立配置]
├── public [静态文件]
├── src [开发代码]
├── template [html favicon 等模板文件]
└── webpack [配置文件]
```

## 💻 使用指令规划
+ [Webpack 5 Practice 仓库](https://github.com/efoxTeam/webpack-5-practice) 
+ 获取 `git clone https://github.com/efoxTeam/webpack-5-practice.git`
+ 安装 `yarn`
+ 调试 `yarn dev`
+ 构建 `yarn build`
+ 正式环境调试 `yarn start` 

### 代码实现
```json
  "scripts": {
    "dev": "cross-env NODE_ENV=development DEPLOY_ENV=dev webpack serve --config ./webpack/config.js",
    "build": "cross-env NODE_ENV=production DEPLOY_ENV=prod webpack --config ./webpack/config.js",
    "start": "serve ./dist --cors -S -p 8000"
  },
```
其中 `NODE_ENV` 为构建环境 `DEPLOY_ENV` 为部署环境，支撑`.dotenv` 

## 🛠 功能 
+ [Webpack 5](https://webpack.js.org/)
+ [Babel 7](https://babeljs.io/)
+ [PostCSS 8](https://postcss.org/)
+ [ESlint](https://sass-lang.com/)
+ [Commitlint](https://postcss.org/)

## 🤝 依赖 

### webpack

- [`webpack`](https://github.com/webpack/webpack)
- [`webpack-cli`](https://github.com/webpack/webpack-cli) - webpack 命令行
- [`webpack-dev-server`](https://github.com/webpack/webpack-dev-server) - webpack 开发服务
- [`ebpack-chain`](https://github.com/neutrinojs/webpack-chain) - webpack 灵活配置 `可以实现插件化配置`
- [`cross-env`](https://github.com/kentcdodds/cross-env) - 跨平台环境命令
- [`webpackbar`](https://github.com/nuxt-contrib/webpackbar) - Nuxt webpack 进度显示插件
### Babel

- [`@babel/core`](https://www.npmjs.com/package/@babel/core) - 将ES6+转换为向后兼容的JavaScript
- [`@babel/plugin-proposal-class-properties`](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties) - 直接在类上使用属性
- [`@babel/preset-env`](https://babeljs.io/docs/en/babel-preset-env) - 智能环境配置

### Loaders

- [`babel-loader`](https://webpack.js.org/loaders/babel-loader/) - 使用 Babel 和 webpack 转译 JavaScript 文件
- [`sass-loader`](https://webpack.js.org/loaders/sass-loader/) -  SCSS 转译 CSS
  - [`sass`](https://sass-lang.com/) - Dart版本的 Sass
- [`postcss-loader`](https://webpack.js.org/loaders/postcss-loader/) - 用postcs处理CSS
  - [`postcss-preset-env`](https://www.npmjs.com/package/postcss-preset-env) - PostCSS 兼容环境默认配置
- [`css-loader`](https://webpack.js.org/loaders/css-loader/) - 对 `@import` 和 `url()` 进行处理
- [`style-loader`](https://webpack.js.org/loaders/style-loader/) - 把 CSS 插入到 DOM 中

### Plugins

- [`clean-webpack-plugin`](https://github.com/johnagan/clean-webpack-plugin) - 清除已构建的产物
- [`copy-webpack-plugin`](https://github.com/webpack-contrib/copy-webpack-plugin) - 复制文件到生产目录
- [`html-webpack-plugin`](https://github.com/jantimon/html-webpack-plugin) - 根据模板生成HTML
- [`mini-css-extract-plugin`](https://github.com/webpack-contrib/mini-css-extract-plugin) - 将 CSS 提取到单独的文件中，为每个包含 CSS 的 JS 文件创建一个 CSS 文件，并且支持 CSS 和 SourceMaps 的按需加载
- [`css-minimizer-webpack-plugin`](https://webpack.js.org/plugins/css-minimizer-webpack-plugin/) - 压缩CSS 文件 取代 `optimize-css-assets-webpack-plugin`
- [`dotenv-webpack`](https://github.com/mrsteele/dotenv-webpack) - 不同部署环境切换到不同配置
- [`eslint-webpack-plugin`](https://github.com/webpack-contrib/eslint-webpack-plugin) - eslint自动格式化

## 🍄 新特征 
+ [es5兼容性配置](https://github.com/efoxTeam/webpack-5-practice/blob/6f8308535a425820819e2e809d792575832276a5/webpack/common.js#L30)
+ [实验性功能](https://github.com/efoxTeam/webpack-5-practice/blob/6f8308535a425820819e2e809d792575832276a5/webpack/common.js#L11)

## 🎯 注意 
> webpack5 对一下内容的相关说明  `持续整理中`
+ `terser-webpack-plugin` 默认支持 
+ `pnp-webpack-plugin` 暂不支持
+ `url-loader` & `file-loader` 用 asset 进行取代 
+ `optimization.minimizer` 设置方式 `[new 自定义插件(), '...']`
+ `webpack-dev-server@4.0` 目前还在开发状态、稳定性有待提升、不支持 `liveload`的 `overlay`
+ `eslint-webpack-plugin` 取代 `eslint-loader`

## 👋 作者 
+ [Ken.Xu](https://github.com/ckken)
