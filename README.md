# React Page Maker

A powerful drag-and-drop React library for building dynamic page layouts. Create, customize, and generate JSON representations of your layouts that can be stored and rendered later.

## Features

- 🎨 **Drag & Drop Interface** - Intuitive drag-and-drop functionality for building layouts
- 🧩 **Flexible Components** - Define custom elements and layouts for your application
- 💾 **JSON Export** - Generate JSON representations of layouts for storage
- 👁️ **Preview Mode** - Render saved layouts from JSON
- 🗑️ **Trash Component** - Easy element removal with drag-to-trash
- ⚡ **Lightweight** - Minimal dependencies, maximum flexibility

## Installation

```bash
npm install react-page-maker
```

## Quick Start

```jsx
import React from 'react';
import {
  Canvas,
  Palette,
  Draggable,
  Dropzone,
  Trash,
  Preview,
  registerPaletteElements
} from 'react-page-maker';

// Register your palette elements
registerPaletteElements([
  {
    type: 'heading',
    component: ({ children }) => <h1>{children}</h1>,
    props: { children: 'Heading' }
  },
  {
    type: 'paragraph',
    component: ({ children }) => <p>{children}</p>,
    props: { children: 'Paragraph text' }
  }
]);

function App() {
  return (
    <div>
      <Palette />
      <Canvas>
        <Dropzone />
      </Canvas>
      <Trash />
    </div>
  );
}

export default App;
```

## Components

### Canvas
The main container for your page builder interface.

```jsx
<Canvas>
  <Dropzone />
</Canvas>
```

### Palette
Displays available elements that can be dragged onto the canvas.

```jsx
<Palette />
```

### Draggable
Makes elements draggable within the canvas.

```jsx
<Draggable id="unique-id" type="element-type">
  {/* Your content */}
</Draggable>
```

### Dropzone
Defines areas where draggable elements can be dropped.

```jsx
<Dropzone />
```

### Trash
Provides a trash area for removing elements from the canvas.

```jsx
<Trash />
```

### Preview
Renders a saved layout from JSON.

```jsx
<Preview data={savedLayoutJSON} />
```

## API

### registerPaletteElements(elements)

Register custom elements that will be available in the palette.

**Parameters:**
- `elements` (Array): Array of element definitions

**Element Definition:**
```javascript
{
  type: 'element-type',        // Unique identifier
  component: ComponentFunction, // React component
  props: {}                     // Default props
}
```

**Example:**
```javascript
import { registerPaletteElements } from 'react-page-maker';

registerPaletteElements([
  {
    type: 'button',
    component: ({ label, onClick }) => (
      <button onClick={onClick}>{label}</button>
    ),
    props: {
      label: 'Click Me',
      onClick: () => console.log('Clicked!')
    }
  },
  {
    type: 'image',
    component: ({ src, alt }) => (
      <img src={src} alt={alt} />
    ),
    props: {
      src: 'placeholder.jpg',
      alt: 'Image'
    }
  }
]);
```

### State Management

Access and manipulate the page builder state:

```javascript
import { state } from 'react-page-maker';

// Get current layout as JSON
const layoutJSON = state.getState();

// Set layout from JSON
state.setState(layoutJSON);

// Subscribe to state changes
state.subscribe((newState) => {
  console.log('State updated:', newState);
});
```

### Core API

```javascript
import { core } from 'react-page-maker';

// Additional core functionality
// See source code for detailed API
```

## Usage Example

### Building a Page

```jsx
import React, { useState } from 'react';
import {
  Canvas,
  Palette,
  Dropzone,
  Trash,
  Preview,
  registerPaletteElements,
  state
} from 'react-page-maker';

// Define your custom elements
registerPaletteElements([
  {
    type: 'hero',
    component: ({ title, subtitle }) => (
      <div className="hero">
        <h1>{title}</h1>
        <p>{subtitle}</p>
      </div>
    ),
    props: {
      title: 'Welcome',
      subtitle: 'Build amazing pages'
    }
  },
  {
    type: 'card',
    component: ({ title, content }) => (
      <div className="card">
        <h3>{title}</h3>
        <p>{content}</p>
      </div>
    ),
    props: {
      title: 'Card Title',
      content: 'Card content goes here'
    }
  }
]);

function PageBuilder() {
  const [savedLayout, setSavedLayout] = useState(null);
  const [previewMode, setPreviewMode] = useState(false);

  const handleSave = () => {
    const layout = state.getState();
    setSavedLayout(layout);
    console.log('Layout saved:', layout);
  };

  const handleLoad = () => {
    if (savedLayout) {
      state.setState(savedLayout);
    }
  };

  return (
    <div className="page-builder">
      <div className="toolbar">
        <button onClick={handleSave}>Save Layout</button>
        <button onClick={handleLoad}>Load Layout</button>
        <button onClick={() => setPreviewMode(!previewMode)}>
          {previewMode ? 'Edit Mode' : 'Preview Mode'}
        </button>
      </div>

      {previewMode ? (
        <Preview data={savedLayout} />
      ) : (
        <div className="builder">
          <aside>
            <Palette />
          </aside>
          <main>
            <Canvas>
              <Dropzone />
            </Canvas>
          </main>
          <aside>
            <Trash />
          </aside>
        </div>
      )}
    </div>
  );
}

export default PageBuilder;
```

## Advanced Usage

### Custom Styling

Style the components to match your application's design:

```css
/* Canvas styling */
.rpm-canvas {
  min-height: 500px;
  border: 2px dashed #ccc;
  padding: 20px;
}

/* Palette styling */
.rpm-palette {
  background: #f5f5f5;
  padding: 15px;
}

/* Draggable element styling */
.rpm-draggable {
  cursor: move;
  margin: 10px 0;
}

/* Trash styling */
.rpm-trash {
  border: 2px dashed #ff4444;
  padding: 20px;
  text-align: center;
}
```

### Nested Dropzones

Create complex layouts with nested dropzones:

```jsx
<Canvas>
  <Dropzone>
    <div className="row">
      <div className="col">
        <Dropzone />
      </div>
      <div className="col">
        <Dropzone />
      </div>
    </div>
  </Dropzone>
</Canvas>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

ISC

## Repository

[https://github.com/keermanish/react-page-maker](https://github.com/keermanish/react-page-maker)

## Author

keermanish@gmail.com

## Keywords

react, page builder, page maker, drag and drop, canvas, palette, layout generator, json, metadata
