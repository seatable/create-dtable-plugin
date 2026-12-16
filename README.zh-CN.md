# create-dtable-plugin

[English](./README.md)

`create-dtable-plugin` 是用于创建 SeaTable React 插件的命令行脚手架。它将 [`seatable-plugin-template`](https://github.com/seatable/seatable-plugin-template) 仓库克隆到新目录，移除模板的 Git 历史，再初始化独立的 Git 仓库并创建首次提交。

## 环境要求

- Node.js 和 npm。
- Git，并配置用于首次提交的用户名和邮箱。
- 能够访问 npm registry 和 GitHub。

## 创建插件

```sh
npm install -g create-dtable-plugin
create-dtable-plugin init my-seatable-plugin
```

CLI 会在当前目录下创建 `my-seatable-plugin/`。请使用当前目录中尚未占用的名称。

也可以通过 npx 直接运行。

```sh
npx create-dtable-plugin init my-seatable-plugin
```

运行 `create-dtable-plugin --help` 查看用法，运行 `create-dtable-plugin --version` 查看已安装的版本。

## 开发生成的插件

项目创建后，进入项目目录，安装依赖并复制本地配置示例。

```sh
cd my-seatable-plugin
npm install
cp src/setting.local.dist.js src/setting.local.js
```

在 `src/setting.local.js` 中填写本地调试所用 SeaTable Base 的配置，然后启动开发服务器。

```sh
npm start
```

在 `src/app.js` 中修改 React 主组件，在 `plugin-config/info.json` 中修改插件信息。运行 `npm run build-plugin`，在 `plugin-zip/` 中生成可安装的 ZIP 包。配置和安装步骤见[模板中文 README](https://github.com/seatable/seatable-plugin-template/blob/master/README.cn.md)。
