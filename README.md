# React Page Maker

[![npm version](https://badge.fury.io/js/react-page-maker.svg)](https://badge.fury.io/js/react-page-maker)
![npm bundle size](https://img.shields.io/bundlephobia/min/react-page-maker?color=%234EC827)
[![Netlify Status](https://api.netlify.com/api/v1/badges/fe14e498-5511-47a3-993c-6d0131568134/deploy-status)](https://app.netlify.com/sites/example-react-page-make/deploys)

A flexible React library for building drag-and-drop page builders and layout editors. Create custom dashboards, form builders, or any layout-based application with ease.

## Features

- 🎯 **Drag & Drop Interface** - Intuitive drag-and-drop functionality out of the box
- 🧩 **Flexible Components** - Define custom elements and layouts to match your needs
- 💾 **State Management** - Export layouts as JSON for storage and later use
- 🎨 **Customizable** - Full control over element appearance and behavior
- 📱 **Nested Layouts** - Support for complex nested structures with multiple dropzones
- 🗑️ **Trash Component** - Built-in delete functionality
- 👁️ **Preview Mode** - Render final output without editing capabilities

## Installation

```bash
npm install --save react-page-maker
```

## Quick Start

[![Demo](https://img.youtube.com/vi/2yzeqrZA5v0/0.jpg)](https://example-react-page-make.netlify.com/)

**[Live Demo](https://example-react-page-make.netlify.com/)** | **[Example Repository](https://github.com/keermanish/example-react-page-maker.git)**

## Usage Guide

### 1. Define Element Types

Create constants for your element types:

```javascript
// constants.js
export const elements = {
  TEXTBOX: 'TEXTBOX',
  LAYOUT_GRID_1_2: 'LAYOUT_GRID_1_2'
};
```

### 2. Create Elements

Each element needs three versions: **palette**, **canvas**, and **preview**.

#### Basic Element Example

```javascript
import React from 'react';
import PropTypes from 'prop-types';
import { FormGroup, Input, Label } from 'reactstrap';
import { Draggable } from 'react-page-maker';

const DraggableTextbox = (props) => {
  const { showBasicContent, showPreview, name } = props;

  // Palette version - shown in the palette sidebar
  if (showBasicContent) {
    return (
      <Draggable {...props}>
        <span>{name}</span>
      </Draggable>
    );
  }

  // Preview version - final rendered output
  if (showPreview) {
    return (
      <FormGroup>
        <Label>{name}</Label>
        <Input type="text" />
      </FormGroup>
    );
  }

  // Canvas version - editable version on canvas
  return (
    <Draggable {...props}>
      <FormGroup>
        <Label>{name}</Label>
        <Input type="text" placeholder="Type here" />
      </FormGroup>
    </Draggable>
  );
};

DraggableTextbox.propTypes = {
  name: PropTypes.string,
  showBasicContent: PropTypes.bool,
  showPreview: PropTypes.bool
};

export default DraggableTextbox;
```

#### Layout Element Example

Layouts contain dropzones where other elements can be placed:

```javascript
import React from 'react';
import { Row, Col } from 'reactstrap';
import { Draggable, Dropzone } from 'react-page-maker';

const DraggableGrid_1_2 = (props) => {
  const { showBasicContent, showPreview, dropzoneProps, childNode, ...rest } = props;

  // Palette version
  if (showBasicContent) {
    return (
      <Draggable {...props}>
        <span>{rest.name}</span>
      </Draggable>
    );
  }

  // Preview version
  if (showPreview) {
    return (
      <Row className="row">
        <Col sm="6">
          {childNode['canvas-1-1'] && childNode['canvas-1-1'].map(e => e)}
        </Col>
        <Col sm="6">
          {childNode['canvas-1-2'] && childNode['canvas-1-2'].map(e => e)}
        </Col>
      </Row>
    );
  }

  // Canvas version with dropzones
  return (
    <Draggable {...props}>
      <span>{rest.name}</span>
      <div className="grid-layout">
        <div className="row">
          <div className="col-sm-6">
            <Dropzone {...dropzoneProps} id="canvas-1-1" />
          </div>
          <div className="col-sm-6">
            <Dropzone {...dropzoneProps} id="canvas-1-2" />
          </div>
        </div>
      </div>
    </Draggable>
  );
};

export default DraggableGrid_1_2;
```

### 3. Register Elements

Register your elements before rendering the palette:

```javascript
import { registerPaletteElements } from 'react-page-maker';
import { elements } from './constants';
import DraggableTextbox from './DraggableTextbox';
import DraggableGrid_1_2 from './DraggableGrid_1_2';

registerPaletteElements([
  {
    type: elements.TEXTBOX,
    component: DraggableTextbox
  },
  {
    type: elements.LAYOUT_GRID_1_2,
    component: DraggableGrid_1_2
  }
]);
```

### 4. Render Palette and Canvas

```javascript
import React, { Component } from 'react';
import { Palette, Canvas, registerPaletteElements } from 'react-page-maker';
import { elements } from './constants';

class PageConfigurator extends Component {
  constructor(props) {
    super(props);
    this.registerPaletteElements();
  }

  registerPaletteElements = () => {
    registerPaletteElements([
      {
        type: elements.TEXTBOX,
        component: DraggableTextbox
      },
      {
        type: elements.LAYOUT_GRID_1_2,
        component: DraggableGrid_1_2
      }
    ]);
  }

  paletteElements = [
    {
      id: 'f1', // Must be unique
      name: 'Input Field',
      type: elements.TEXTBOX
    },
    {
      id: 'g1',
      name: 'Two Column Layout',
      type: elements.LAYOUT_GRID_1_2
    }
  ];

  render() {
    return (
      <div className="container-fluid">
        <div className="row">
          <div className="col-sm-8 canvas-wrapper">
            <Canvas />
          </div>
          <div className="col-sm-4 palette-wrapper">
            <Palette paletteElements={this.paletteElements} />
          </div>
        </div>
      </div>
    );
  }
}

export default PageConfigurator;
```

## API Reference

### Components

#### `<Draggable>`

Wrapper component that provides drag functionality to elements.

| Prop | Type | Description |
|------|------|-------------|
| `id` | String | Unique identifier for the element |
| `name` | String | Display name of the element |
| `draggable` | Boolean | Enable/disable dragging (default: `true`) |
| `type` | String | Element type identifier |
| `payload` | Object | Custom data to attach to the element |

#### `<Palette>`

Container for available elements that can be dragged onto the canvas.

| Prop | Type | Description |
|------|------|-------------|
| `paletteElements` | Array | Array of element objects to display |

#### `<Dropzone>`

Area where elements can be dropped.

| Prop | Type | Description |
|------|------|-------------|
| `id` | String | Unique identifier for the dropzone |
| `capacity` | Number | Maximum number of elements allowed |
| `allowHorizontal` | Boolean | Enable horizontal drop layout (default: vertical) |
| `initialElements` | Array | Pre-populate dropzone with elements |
| `placeholder` | String | Text shown when empty (default: "Drop Here.") |
| `onDrop` | Function | Callback triggered when element is dropped |
| `onElementMove` | Function | Callback triggered when element moves between dropzones |

**onDrop Example:**

```javascript
_onDrop = (data, cb, { dropIndex, currentElements }) => {
  // Customize element data before adding
  const name = window.prompt('Enter field name');
  const id = window.prompt('Enter field ID');

  cb({
    ...data,
    name: name || data.name,
    id: id || data.id
  });
}

<Dropzone
  id="d1"
  capacity={4}
  initialElements={[]}
  placeholder="Drop Here"
  onDrop={this._onDrop}
  {...dropzoneProps}
/>
```

**Advanced: Manual State Updates**

Use `dangerouslySetElements` for direct state manipulation:

```javascript
onSomeAction = () => {
  const current = this.currentDropzone.current;
  
  // Option 1: Reset with new elements
  current && current.dangerouslySetElements([element1, element2]);
  
  // Option 2: Transform current elements
  current && current.dangerouslySetElements((currentElements) => 
    currentElements.map(doSomeTweaks)
  );
}

<Dropzone ref={this.currentDropzone} {...requiredProps} />
```

#### `<Canvas>`

Top-level dropzone component representing the main work area. This is an extended `Dropzone` with predefined properties.

#### `<Trash>`

Delete component for removing elements from the canvas.

| Prop | Type | Description |
|------|------|-------------|
| `onBeforeTrash` | Function | Callback before element is deleted (return `false` to cancel) |
| `onAfterTrash` | Function | Callback after element is deleted |

**Example:**

```javascript
_onBeforeTrash = (elementToBeTrashed) => {
  // Return false to prevent deletion
  return window.confirm('Are you sure you want to delete this?');
}

_onAfterTrash = () => {
  console.log('Element deleted. New state:', state.getState());
}

<Trash 
  onBeforeTrash={this._onBeforeTrash} 
  onAfterTrash={this._onAfterTrash} 
/>
```

#### `<Preview>`

Renders the final output without editing capabilities.

**Basic Usage:**

```javascript
<Preview />
```

**Custom Layout:**

```javascript
<Preview>
  {({ children }) => (
    <div className="custom-preview-wrapper">
      <h2>Preview</h2>
      {children}
    </div>
  )}
</Preview>
```

### State Management

The `state` object provides methods to interact with the canvas state.

```javascript
import { state } from 'react-page-maker';
```

#### Methods

##### `getState()`

Returns the current state of the canvas.

```javascript
const currentState = state.getState();
```

##### `getStorableState()`

Returns a serializable version of the state that can be stored on the server.

```javascript
const storableState = state.getStorableState();
const jsonString = JSON.stringify(storableState);
// Save jsonString to database
```

##### `clearState(cb)`

Clears the canvas and resets state.

```javascript
state.clearState(() => {
  console.log('Canvas cleared successfully');
});
```

##### `getElementParent(dropzoneID, parentID)`

Returns the parent layout element.

```javascript
const parent = state.getElementParent(dropzoneID, parentID);
```

##### `getElement(elementID, dropzoneID, parentID)`

Returns details of a specific element.

```javascript
const element = state.getElement(elementID, dropzoneID, parentID);
```

##### `removeElement(elementID, dropzoneID, parentID, cb)`

Removes an element from the tree.

```javascript
state.removeElement(elementID, dropzoneID, parentID, () => {
  console.log('Element removed');
});
```

##### `updateElement(elementID, dropzoneID, parentID, newData, cb)`

Updates element properties (`name`, `type`, `payload`).

```javascript
state.updateElement(
  elementID, 
  dropzoneID, 
  parentID, 
  { name: 'New Name', payload: { custom: 'data' } },
  () => {
    console.log('Element updated');
  }
);
```

##### `addEventListener(event, callback)`

Subscribes to state changes. Supported events: `'change'`, `'flush'`, `'removeElement'`, `'updateElement'`.

```javascript
const unsubscribe = state.addEventListener('change', (newState) => {
  console.log('State changed:', newState);
});
```

##### `removeEventListener(event, callback)`

Unsubscribes from state changes.

```javascript
state.removeEventListener('change', unsubscribe);
```

## Best Practices

1. **Unique IDs**: Always ensure element and dropzone IDs are unique
2. **Register Early**: Call `registerPaletteElements()` before rendering the palette (e.g., in constructor or `componentWillMount`)
3. **Three Versions**: Always implement all three versions (palette, canvas, preview) for each element
4. **Pass Props**: Always spread props to `<Draggable>` and pass `dropzoneProps` to `<Dropzone>`
5. **State Management**: Use the state API for complex operations instead of direct manipulation

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

ISC

## Links

- [NPM Package](https://www.npmjs.com/package/react-page-maker)
- [Live Demo](https://example-react-page-make.netlify.com/)
- [Example Repository](https://github.com/keermanish/example-react-page-maker.git)
- [GitHub Repository](https://github.com/keermanish/react-page-maker)
