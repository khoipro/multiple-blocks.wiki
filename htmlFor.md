In React, you can't use `for` attribute with label. Instead of that you must use `htmlFor`.

```javascript
<label htmlFor="input"></label>
<input name="input" id="input">
```

A same case is `className`

## Refers

https://reactjs.org/docs/dom-elements.html#htmlfor