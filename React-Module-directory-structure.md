```
└ ModuleName/
  │
  ├ assets/
  │ ├ css/
  │ │ └ IndexController/
  │ │   ├ controllerAction.css <-- Automatically included Stylesheet
  │ │   └ ...
  │ │
  │ ├ img/
  │ │ └ ...
  │ │
  │ └ js/
  │   └ IndexController/
  │     ├ controllerAction.js <--- Automatically included Javascript
  │     └ ...
  │
  ├ .fronted/ <------------------------------------------------- DEV
  │ └ IndexController/
  │ │ └ controllerAction/
  │ │   ├ Action.js
  │ │   ├ index.js
  │ │   ├ routes.js
  │ │   └ ...
  │ ├ Circle.scss
  │ ├ ErrorBoundary.js
  │ ├ I18n.js
  │ ├ LoadingCircle.js
  │ └ NavItem.js
  │
  ├ src/
  │ └ Controllers/
  │   └ IndexController.php
  │
  ├ views/
  │ └ IndexController/
  │ │ └ ..
  │ │
  │ ├ entrypoints.json*
  │ ├ manifest.json*
  │ └ runtime.js*
  │
  ├ .gitignore <------------------------------------------------ DEV
  ├ package.json <---------------------------------------------- DEV
  ├ webpack.config.js <----------------------------------------- DEV
  ├ yarn.lock <------------------------------------------------- DEV
  ├ yarn-error.log <-------------------------------------------- DEV
  └ extension.json 
```

`*` Is automatically created via `@symfony/webpack-encore` and the command `yarn encore production/dev`