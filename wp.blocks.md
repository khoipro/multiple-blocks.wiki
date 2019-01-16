## Import

```javascript
const { registerBlockType } = wp.blocks;
```

## Usage

```javascript

const blockAttributes = {}

registerBlockType( 'multiple-blocks/two-up', {
  title: __('Two Up'),
  icon: 'shield',
  category: 'layout',
  keywords: [
    _x('two-up', 'keyword', 'multiple-blocks'),
    _x('column', 'keyword', 'multiple-blocks')
  ],
  attributes: blockAttributes
  edit( { attributes, setAttributes } ) {}
  save( { attributes } ) {}
  deprecated( { attributes } ) {}
})
```