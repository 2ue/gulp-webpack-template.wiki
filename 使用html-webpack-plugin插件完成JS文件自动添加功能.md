## 使用html-webpack-plugin插件完成JS文件自动添加功能

#### example

假设`webpack.config.js`的`output.path`为`dist/`(后面会用到);

下面是一个完整的`html-webpack-plugin`配置

``` javascript
obj = {
    template: path.join(__dirname, 'default_index.ejs'),
    title: 'Gulp-Webpack',
    filename: 'index.html',
  	template: 'index.html',
    hash: false,
    inject: true,
    compile: true,
    favicon: false,
    minify: false,
    cache: true,
    showErrors: true,
    chunks: 'all',
    excludeChunks: [],
    xhtml: false
}
```

#### 参数解释

##### title（string | 非必填）

生成的HTML文件的titile

##### filename（string  | 必填）

生成的HTML文件名，生成文件路径默认为`output.path`，即`dist/index.html`

若要指定目录，则写成`views/index.html`，则会生成到`dist/views/index.html`

则写成`../views/index.html`，则会生成到`views/index.html`，`views`和`dist`目录同级

#### 参考

- [html-webpack-plugin插件github](https://github.com/ampedandwired/html-webpack-plugin)
