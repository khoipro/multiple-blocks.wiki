Document: https://wordpress.org/gutenberg/handbook/designers-developers/developers/components/text-control/

## Import

```javascript
const { TextControl } = wp.components;
```

## Usage (Untested)

```javascript
// edit
<InspectorControls key="inspector">
  <PanelBody>
    <PanelRow>
      <TextControl
        label={ __('Title') }
        value={ props.attributes.title }
        onChange={(title) => props.attributes.title = title}
      />
    </PanelRow>
  </PanelBody>
</InspectorControls>
```