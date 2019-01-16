## Import

```javasript
const { Button } = wp.components;
```

## Usage

```javascript
edit( { attributes, setAttributes } ) {
  return (
    <Button
      onClick={ openEvent }
      className="button button--large"
    >
  )
}
```

## Cases

### Placeholder

```javascript
const { Placeholder }  = wp.components

edit( { attributes, setAttributes } ) {
return (
      <Fragment>
        <Inspector {...{ ...props }} />
        <Placeholder
          key='two-up__placeholder'
          icon='columns'
          label={__('Columns')}
          instructions={__('Add column to create layout')}
        />
      </Fragment>
    )
}
```

