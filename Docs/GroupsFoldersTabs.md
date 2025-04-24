# Groups, Folders and Tabs

# Groups

Groups are used to group together some elements. They have no visual change but provide useful functionality for organizing and managing related elements.

Groups can be created on the `Lace`, in other groups or in folders and tabs.

To create a group you can call the `addGroup` method on the `Lace`, another `GroupElement`, a `FolderElement` or a `LaceTab`. The `addGroup` method then returns a new `GroupElement` which you can then add new elements to.

### `addGroup(options?: GroupOptions): GroupElement`

Creates a new `GroupElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `GroupOptions` | _(Optional)_ Configuration options to customize the group. |

**Returns:** `GroupElement` - The instance of the newly created and added group.

<br>

**Configuration Options (`GroupOptions`)**

``` typescript
lace.addGroup({
    small: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `small` | `boolean` | `true` | Make the UI elements a bit smaller, for most compact data-driven inspectors, this looks the best.  |

<br>

# `GroupElement`

A container that groups together some elements. Useful for hiding and showing different groups of elements or for getting change updates and updating a group of elements.

## Methods

### `add(element: LaceElement): void`

Adds a new `LaceElement` to the `GroupElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to add (e.g. slider, text, ...). |

<br>

### `addGroup(options?: GroupOptions): GroupElement`

Creates a new `GroupElement`, adds it to the `GroupElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `GroupOptions` | _(Optional)_ Configuration options to customize the group. |

**Returns:** `GroupElement` - The instance of the newly created and added group.

<br>

### `addFolder(options?: FolderOptions): FolderElement`

Creates a new `FolderElement`, adds it to the `GroupElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `FolderOptions` | _(Optional)_ Configuration options to customize the folder. |

**Returns:** `FolderElement` - The instance of the newly created and added folder.

> Folders are explained in the next chapter.

<br>

### `reset(): void`

Resets the group element, removing all child elements and clearing the internal state.

> **Warning:** This method will remove all child elements and clear the internal state of the group element. This action cannot be undone. Use with caution.

<br>

### `hide(element: LaceElement): void`

Hides a previously added `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to hide. |

<br>

### `show(element: LaceElement): void`

Shows a previously added and hidden `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to show. |

<br>

# Folders

Folders are used to render foldouts that hold some elements.

Folders can be created on the `Lace`, in other folders or in groups and tabs.

To create a group you can call the `addFolder` method on the `Lace`, a `GroupElement`, another `FolderElement` or a `LaceTab`. The `addFolder` method then returns a new `FolderElement` which you can then add new elements to.

### `addFolder(label: string, options?: FolderOptions): FolderElement`

Creates a new `FolderElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The name of the folder, this string will be shown on the foldout. |
| `options` | `FolderOptions` | _(Optional)_ Configuration options to customize the folder. |

**Returns:** `FolderElement` - The instance of the newly created and added folder.

<br>

**Configuration Options (`FolderOptions`)**

``` typescript
lace.addFolder("Folder", {
    darkMode: false,
    small: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `darkMode` | `boolean` | `false` | Render the whole UI in light or dark mode (just sets the Shoelace theme).  |
| `small` | `boolean` | `true` | Make the UI elements a bit smaller, for most compact data-driven inspectors, this looks the best.  |

<br>

# `FolderElement`

A container that groups together some elements. Useful for hiding and showing different groups of elements or for getting change updates and updating a group of elements.

## Methods

### `add(element: LaceElement): void`

Adds a new `LaceElement` to the `FolderElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to add (e.g. slider, text, ...). |

<br>

### `addGroup(options?: GroupOptions): GroupElement`

Creates a new `GroupElement`, adds it to the `FolderElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `GroupOptions` | _(Optional)_ Configuration options to customize the group. |

**Returns:** `GroupElement` - The instance of the newly created and added group.

<br>

### `addFolder(options?: FolderOptions): FolderElement`

Creates a new `FolderElement`, adds it to the `FolderElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `FolderOptions` | _(Optional)_ Configuration options to customize the folder. |

**Returns:** `FolderElement` - The instance of the newly created and added folder.

<br>

### `hide(element: LaceElement): void`

Hides a previously added `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to hide. |

<br>

### `show(element: LaceElement): void`

Shows a previously added and hidden `LaceElement`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to show. |

<br>

# Tabs