# Prerequisites

* install jasmine-npm (see https://github.com/jasmine/jasmine-npm)

# Using tiUnit in your project

* install tiunit (add a dependency to your package.json or install it manually)

```
 "devDependencies": {
    "tiunit": "git+ssh://github.com/aca-mobile/ti-unit.git#1.0.0",
```
or 
```
npm install git+ssh://github.com/aca-mobile/ti-unit.git#1.0.0 --save-dev
```

* create 'spec' folder in the root of your project (folder with tiapp.xml)
* place all your test files inside this folder, the filenames of test files must end with _spec.js
