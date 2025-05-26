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
    small: true,
    open: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `darkMode` | `boolean` | `false` | Render the whole UI in light or dark mode (just sets the Shoelace theme).  |
| `small` | `boolean` | `true` | Make the UI elements a bit smaller, for most compact data-driven inspectors, this looks the best.  |
| `open` | `boolean` | `true` | If the folder should be open or closed by default. |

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

Tabs are used to provide different pages for elements.

Tabs can be created on the `Lace`.

To create a tab you can call the `addTab` method on the `Lace`. The `addTab` method then returns a new `TabElement` which you can then add the actual tabs to.

**Important:** Just adding a `TabElement` to a `Lace` using the `addTab` method does not add an actual tab. The `TabElement` just represents the container for some tabs. To actually add the tabs there is a `addTab` method on the `TabElement` which returns a `LaceTab`. The `LaceTab` is the actual tab that you can add new elements to. Refer to the `LaceTab` documentation [here](#lacetab).

### `addTab(options?: TabOptions): TabElement`

Creates a new `TabElement`, adds it to the `Lace` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `TabOptions` | _(Optional)_ Configuration options to customize the tabs. |

**Returns:** `TabElement` - The instance of the newly created and added tabs.

<br>

**Configuration Options (`FolderOptions`)**

``` typescript
lace.addtab({
    vertical: false,
    onTabChange: () => {}
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `vertical` | `boolean` | `false` | Render tabs on the left side instead of the top.  |
| `onTabChange` | `Function` | `() => {}` | Provides a callback if the tabs are changed.  |

<br>

# `TabElement`

The container for adding new tabs.

## Methods

### `addTab(label: string, iconName: string, iconLibrary?: string): LaceTab`

Creates a new `LaceTab`, adds it to the `TabElement` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The name of the tab, this is a unique identifier for the tab. |
| `iconName` | `string` | The name of the icon to use for this tab. Find more information [here](https://shoelace.style/components/icon/#icon-libraries). |
| `iconLibrary` | `string` | _(Optional)_ The name of the icon library to use for this tab's icon. Find more information [here](https://shoelace.style/components/icon/#icon-libraries). |

**Returns:** `LaceTab` - The instance of the newly created and added tab.

<br>

### `show(label: string): void`

Focuses and opens a tab specified by the provided label.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The name of the tab to show. |

<br>

### `getActiveTab(): string`

Gets the name of the currently active tab. Often used together with the `onTabChange` callback from the `TabOptions`.

**Returns:** `string` - The name of the currently active tab.

<br>

### `next(): void`

Show the next tab in the list. If the last tab is active, it will loop back to the first tab.

<br>

# `LaceTab`

The actual tab that holds all of the elements.

## Methods

### `add(element: LaceElement): void`

Adds a new `LaceElement` to the `LaceTab`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `element` | `LaceElement` | The element to add (e.g. slider, text, ...). |

<br>

### `addGroup(options?: GroupOptions): GroupElement`

Creates a new `GroupElement`, adds it to the `LaceTab` and returns it.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `GroupOptions` | _(Optional)_ Configuration options to customize the group. |

**Returns:** `GroupElement` - The instance of the newly created and added group.

<br>

### `addFolder(options?: FolderOptions): FolderElement`

Creates a new `FolderElement`, adds it to the `LaceTab` and returns it.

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