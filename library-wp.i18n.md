## Import

```javascript
const { __ } = wp.i18n;
```

or 

```javascript
const { __, _x } = wp.i18n;
```

## Usage

With `__`:

```javascript
__( 'two up' )
```

or with `_x`, you can leave a comment to translators

```javascript
_x( 'section', 'keyword', 'multiple-blocks' )
```
