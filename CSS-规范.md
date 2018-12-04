### 目录结构

```less
.
└── sass
    ├── _init
    │   ├── _init.scss      // 每个scss都需要引用这个文件，这个文件引用了下面两个文件
    │   ├── _mixin.scss     // 封装的一些辅助方法
    │   └── _variable.scss  // 全局用到的参数
    ├── global              // 全局样式
    │   ├── _acss.scss      // 原子化CSS
    │   ├── _reset.scss     // 样式重置
    │   ├── _base.scss      // 基础样式
    │   └── index.scss      // 这个文件引用了以上所有文件
    └── index
        └── index.scss
```

- 这边建议所有不会直接编译出的 CSS 的代码都以 " _ " 开头；
- 所有 SCSS 文件都需要引入 `_init/_init.scss` 文件；
- global 文件夹用于存放每个页面都需要用的样式文件；

### 基础代码

1. [CSS Variable「 参数 」](https://github.com/yued-fe/FE-BP/issues/1) 
2. [CSS Mixin 「 辅助方法 」](https://github.com/yued-fe/FE-BP/issues/2)
3. [CSS Reset 「 样式重置 」](https://github.com/yued-fe/FE-BP/issues/3)
4. [CSS Base 「 基础样式 」](https://github.com/yued-fe/FE-BP/issues/4)
5. [ACSS 「 原子化CSS 」](https://github.com/yued-fe/FE-BP/issues/5)