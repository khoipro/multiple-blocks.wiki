Document: https://wordpress.org/gutenberg/handbook/designers-developers/developers/components/panel/

## Import

```javascript
import { Panel, PanelBody, PanelRow } from '@wordpress/components';
```

## Usage

Add as a child element of `InspectorControls`

```javascript
edit() {
<InspectorControls>
  <Panel header="My Panel">
        <PanelBody
            title="My Block Settings"
            icon="welcome-widgets-menus"
            initialOpen={ true }
        >
            <PanelRow>
                My Panel Inputs and Labels
            </PanelRow>
        </PanelBody>
  </Panel>
</InspectorControls>
}