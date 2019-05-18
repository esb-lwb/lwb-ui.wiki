Setting up a development environment requires a few steps. First of all you need a working Atom :wink:.

The lwb-ui consist of 2 repositories, the main clojure code (this one) and the [Atom plugin](https://github.com/esb-lwb/lwb-ui-bin). The Atom plugin is a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) inside the `plugin/` directory.
Once you cloned this repository you need to initialize the submodule:
```sh
git submodule init
git submodule update
cd plugin
git checkout master
```

If you have lwb-ui installed, remove it:
```
apm delete lwb-ui
```

Now tell atom that the `plugin/` directory is a local plugin:
```
cd plugin
apm install
apm link
```

You need shadow-cljs:
````
npm init -y
npm install shadow-cljs
````

By now the lwb-ui is available in atom, uses the latest updates from the *master* branch and you are ready to start hacking.
```
npx slein run -m build/releasehadow-cljs watch lwb-ui
```

# Code Structure
The ClojureScript code lives inside of the `src/cljs` directory. All plugin related stuff lives inside of the plugin directory: 
```sh
plugin/
├── keymaps/ #keyboard shortcuts
├── lib/ #compiled js code
├── lwb-proj/ #Leiningen project with the lwb.jar
├── menus/ #menu entries
├── package.json #package configuration
└── styles/ #LESS files
```

# Tricks
- Read the [Atom Flight Manual](http://flight-manual.atom.io/hacking-atom/).
- Using  `cmd+shift+i` inside atom fires up the chrome developer console.
