# @nuka9510/simple-validation - Wiki

- simple validation util for web front-end

---

## Install

```shell
npm i @nuka9510/simple-validation
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-validation": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-validation": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-validation": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

- js

```js
const validation = new simpleValidation.Validation({ regex: { test: /^test/ } });

validation.run(form);

console.debug(validation.result);
```

- mjs

```js
import { Validation } from "@nuka9510/simple-validation";

const validation = new Validation({ regex: { test: /^test/ } });

validation.run(form);

console.debug(validation.result);
```

- cjs

```js
const simpleValidation = require('@nuka9510/simple-validation'),
validation = new simpleValidation.Validation({ regex: { test: /^test/ } });

validation.run(form);

console.debug(validation.result);
```

---

## [Types](https://github.com/nuka9510/simple-validation/wiki/Types)

- `@nuka9510/simple-validation`에서 사용되는 `type`들의 정의

---

## [Interfaces](https://github.com/nuka9510/simple-validation/wiki/Interfaces)

> ### [result](https://github.com/nuka9510/simple-validation/wiki/Interfaces#result)
> - 결과 값 객체
> ### [dateEl](https://github.com/nuka9510/simple-validation/wiki/Interfaces#dateel)
> ### [el](https://github.com/nuka9510/simple-validation/wiki/Interfaces#el)
> - validation check할 Element를 담는 객체
> ### [radio](https://github.com/nuka9510/simple-validation/wiki/Interfaces#radio)
> ### [regex](https://github.com/nuka9510/simple-validation/wiki/Interfaces#regex)
> - validation에 사용할 정규식을 담은 객체
> ### [config](https://github.com/nuka9510/simple-validation/wiki/Interfaces#config)
> - validation 초기화를 위한 객체

---

## [Classes](https://github.com/nuka9510/simple-validation/wiki/Classes)

> ### [Validation](https://github.com/nuka9510/simple-validation/wiki/Classes#validation)
> - Validation Check를 위한 객체
>> #### [Constructor](https://github.com/nuka9510/simple-validation/wiki/Classes#constructor)
>> #### [Instance properties](https://github.com/nuka9510/simple-validation/wiki/Classes#instance-properties)
>> #### [Instance methods](https://github.com/nuka9510/simple-validation/wiki/Classes#instance-methods)

---

## Example

```
┌── js
│  └── index.mjs
└── view
   └── index.html
```

* js/index.mjs

```js
import { Validation } from "@nuka9510/simple-validation";

class Index {
  constructor() {
    this.onValidationCheckClick = this.onValidationCheckClick.bind(this);

    this.init();
  }

  init() {
    document.querySelectorAll('[data-action="validation-check-click"]')
            .forEach((...arg) => { arg[0].addEventListener('click', this.onValidationCheckClick); });
  }

  onValidationCheckClick(ev) {
    const validation = new Validation({ regex: { test: /^test/ } }),
    result = document.querySelector('[data-name="result"]');

    validation.run(form);

    console.log(validation.result);

    result.innerHTML = JSON.stringify(validation.result);
  }

}

new Index();
```

* view/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <form name="form">
    <input type="text" name="test" data-sv-pattern="test" required="test">
    <button type="button" data-action="validation-check-click">validation-check</button>
  </form>
  <div data-name="result"></div>
</body>
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-validation": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-validation/dist/esm/index.min.mjs" }
  }
</script>
<script type="module" src="../js/index.mjs"></script>
</html>
```