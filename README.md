# create-dtable-plugin

[简体中文](./README.zh-CN.md)

`create-dtable-plugin` is a command-line tool for scaffolding React plugins for SeaTable. It clones the [`seatable-plugin-template`](https://github.com/seatable/seatable-plugin-template) repository into a new directory, removes the template's Git history, and creates a fresh Git repository with an initial commit.

## Requirements

- Node.js and npm.
- Git with an author name and email configured for the initial commit.
- Network access to the npm registry and GitHub.

## Create a plugin

```sh
npm install -g create-dtable-plugin
create-dtable-plugin init my-seatable-plugin
```

The CLI creates `my-seatable-plugin/` in the current directory. Choose an available directory name.

You can also run the CLI directly with npx.

```sh
npx create-dtable-plugin init my-seatable-plugin
```

Run `create-dtable-plugin --help` for usage and `create-dtable-plugin --version` to check the installed version.

## Work on the generated plugin

After scaffolding, enter the project directory, install its dependencies, and copy the local settings example.

```sh
cd my-seatable-plugin
npm install
cp src/setting.local.dist.js src/setting.local.js
```

Fill in `src/setting.local.js` with the settings for the SeaTable base you want to use for local development, then start the development server.

```sh
npm start
```

Edit the main React component in `src/app.js` and the plugin metadata in `plugin-config/info.json`. Run `npm run build-plugin` to create an installable ZIP archive in `plugin-zip/`. See the [template README](https://github.com/seatable/seatable-plugin-template#readme) for configuration and installation details.
