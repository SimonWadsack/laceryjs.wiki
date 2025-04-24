# Usage

## Getting Started

To create your first UI you need some `HtmlElement` to start with. For example, you can use a `<div>` element as a container for your UI components. Here is a small example:

```html
<div id="laceryui"></div>
```

Now you can create a new `Lace`, this is the container that houses all of your UI elements:

``` typescript
const container = document.getElementById('laceryui');
const lace = new Lace(container);
```

Then you can start to add your first elements, such as a simple number input. But before we can actually add anything to our `Lace`, we need some object to bind to. 

Every `LaceElement` binds to a field of some object, sometimes you want this to be an actual object from your project and sometimes you can create a new custom object just for your UI, that's what is shown next:

``` typescript
const VARS = { value: 1 };
```

Now we can create a new `NumberElement` and give it the object `VARS` and the field we want to bind to, in this case `"value"`. We also provide a label that should be shown besides the element:

``` typescript
const numberElement = new NumberElement("Label", VARS, "value");
```

Then we can add it to our `Lace`:

``` typescript
lace.add(numberElement);
```

And that is already it, create your `Lace`, create your elements and add them. Now when the number input is changed the variable `value` of `VARS` is also changed.

> **Note:**
> Alternatively, you can directly add a new `NumberElement` to your `Lace` without assigning it to a variable first:
> 
> ``` typescript
> lace.add(new NumberElement("Label", VARS, "value"));
> ```
> 
> This approach is more concise and works well if you don't need to reference the `NumberElement` later in your code.

You can find all available elements [here](Elements) and how to build your own custom elements [here](Custom).

The `Lace` class has a few more options and methods:

<br>
<br>

# `Lace` class
`Lace` is the core class that acts as your UI container. All UI components are added and managed through a `Lace` instance.

## Constructor

``` typescript
new Lace(container: HTMLElement, options?: LaceOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `container` | `HTMLElement` | The DOM element where the UI will be rendered. |
| `options` | `LaceOptions` | _(Optional)_ Configuration options to customize appearance. |

<br>

**Configuration Options (`LaceOptions`)**

``` typescript
new Lace(container, {
    darkMode: false,
    small: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `darkMode` | `boolean` | `false` | Render the whole UI in light or dark mode (just sets the Shoelace theme).  |
| `small` | `boolean` | `true` | Make the UI elements a bit smaller, for most compact data-driven inspectors, this looks the best.  |

## Methods

### `add(element: LaceElement): void`

Adds a new `LaceElement` to the `Lace`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to add (e.g. slider, text, ...). |

<br>

### `addGroup(options?: GroupOptions): GroupElement`

Creates a new `GroupElement`, adds it to the `Lace` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `GroupOptions` | _(Optional)_ Configuration options to customize the group. |

**Returns:** `GroupElement` - The instance of the newly created and added group.

> Refer to [here](GroupsFoldersTabs) for more information about groups, folders and tabs.

<br>

### `addFolder(options?: FolderOptions): FolderElement`

Creates a new `FolderElement`, adds it to the `Lace` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `FolderOptions` | _(Optional)_ Configuration options to customize the folder. |

**Returns:** `FolderElement` - The instance of the newly created and added folder.

> Refer to [here](GroupsFoldersTabs) for more information about groups, folders and tabs.

<br>

### `addTab(options?: TabOptions): TabElement`

Creates a new `TabElement`, adds it to the `Lace` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `TabOptions` | _(Optional)_ Configuration options to customize the tabs. |

**Returns:** `TabElement` - The instance of the newly created and added tabs.

> Refer to [here](GroupsFoldersTabs) for more information about groups, folders and tabs.

<br>

### `hide(element: LaceElement): void`

Hides a previously added `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to hide. |

<br>

### `hideAll(): void`

Hides all previously added `LaceElements`.

> **Note**: Newly added elements will not be hidden automatically.


<br>

### `show(element: LaceElement): void`

Shows a previously added and hidden `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to show. |

<br>

### `showAll(): void`

Shows all previously added and hidden `LaceElements`.

## Internal Methods

> **Note:** These methods are primarily intended for internal use within the library. While they are publicly accessible to support advanced use cases, using them directly may result in unexpected or undefined behavior. Proceed with caution and only use them if you fully understand their implications. They are documented here for completeness.

### `connect(element: LaceElement): void`

Connects a `LaceElement` to the `Lace`. 

Connecting means when a field of an object is updated, other `LaceElements` that access the same object and field are also updated. It is used to keep a consistent state of all displayed objects and values.
 
| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to connect. |

<br>

### `disconnect(element: LaceElement): void`

Disconnects a `LaceElement` from the `Lace`.

Refer to the [connect](#connectelement-laceelement-void) method for more details.
 
| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to disconnect. |