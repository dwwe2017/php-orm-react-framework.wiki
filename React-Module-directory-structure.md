```
└ ModuleName/
  │
  ├ assets/
  │ ├ css/
  │ │ └ IndexController/
  │ │   └ controllerAction.css
  │ │   └ ...
  │ │
  │ ├ img/
  │ │ └ ...
  │ │
  │ └ js/
  │   └ IndexController/
  │     └ controllerAction.js
  │     └ ...
  │
  ├ .fronted/ (DEV)
  │ └ IndexController/
  │ │ └ controllerAction/
  │ │   ├ Action.js
  │ │   ├ index.js
  │ │   └ routes.js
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
  └ extension.json
```

`*` Is automatically created via `@symfony/webpack-encore`