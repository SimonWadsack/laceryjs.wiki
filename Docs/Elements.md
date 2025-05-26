# Elements

The following document explains the `LaceElement` class and every element available in the library.

To get more details about the `GroupElement`, `FolderElement` and `TabElement` refer to [here](GroupsFoldersTabs).

For an introduction and how to use the elements please refer to [Getting Started](Usage#getting-started).

To build your own custom element refer to [here](Custom).

# `LaceElement` class

The `LaceElement` class is the abstract base class for all elements that can be added to a `Lace`. There are some methods that can be useful when working with these elements that are defined by the `LaceElement` class. Some methods and functionality however is used for creating new elements, to learn about building your own element based on this class refer to [here](Custom).

## Methods

### `update(): void`

Updates the element to the current binding, really important if you want to change the object and fields in your code and reflect the changes back to the UI.

<br>

### `onChange(callback: () => void): LaceElement`

This method allows you to register a callback function that will be executed whenever the element's value changes.

| Parameter | Type       | Description                              |
| --------- | ---------- | ---------------------------------------- |
| `callback`| `() => void` | A function to execute when the value changes. |

**Returns:** `LaceElement` - The instance of the element, enabling method chaining.

**Example:**

```typescript
element.onChange(() => {
    console.log("The element's value has changed!");
});
```

<br>

> **Note** If you need multiple callbacks that should be invoked when the value changes you can use `registerUpdateCallback(callback: () => void): void` and `deregisterUpdateCallback(callback: () => void): void`. Both of these methods were created for internal use but can be used for more complex update handling.
> 
> The best practice is however, to just set the `onChange` method with everything that is needed.

<br>

All other methods are mainly for internal use. To learn about all further methods that are exposed by `LaceElement` please refer to the [here](Custom).

<br>

# `NumberElement`

A number input with a label and small buttons to increase and decrease the number.

The field of the object that is bound needs to be a **`number`**.

## Constructor

``` typescript
new NumberElement(label: string, obj: any, key: string, options?: NumberOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `NumberOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`NumberOptions`)**

``` typescript
new NumberElement("label", VARS, "value", {
    help: "",
    step: 1
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the number input. |
| `step` | `number` | `1` | The amount to increase and decrease when using the small number input buttons.  |

<br>

# `TextElement`

A one-line text input with a label.

The field of the object that is bound needs to be a **`string`**.

## Constructor

``` typescript
new TextElement(label: string, obj: any, key: string, options?: TextOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `TextOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`TextOptions`)**

``` typescript
new TextElement("label", VARS, "value", {
    help: ""
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the text input. |

<br>

# `BooleanElement`

A checkbox with a label.

The field of the object that is bound needs to be a **`boolean`**.

## Constructor

``` typescript
new BooleanElement(label: string, obj: any, key: string, options?: BooleanOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `BooleanOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`BooleanOptions`)**

``` typescript
new BooleanElement("label", VARS, "value", {
    help: ""
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the boolean input. |

<br>

# `SliderElement`

A slider with a number input and a label.

The field of the object that is bound needs to be a **`number`**.

## Constructor

``` typescript
new SliderElement(label: string, obj: any, key: string, options?: SliderOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `SliderOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`SliderOptions`)**

``` typescript
new SliderElement("label", VARS, "value", {
    help: "",
    min: 0,
    max: 100,
    step: 1
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the slider input. |
| `min` | `number` | `0` | The minimum number to input. |
| `max` | `number` | `100` | The maximum number to input. |
| `step` | `number` | `1` | The amount to increase and decrease when using the small number input buttons.  |

<br>

# `ColorElement`

A color input with a RGB picker and some predefined swatches and a label.

The field of the object that is bound needs to be a **`string`** and will be set to `rgb` format, so for example `rgb(42, 142, 242)`. It can initially contain any HTML supported color such as hex.

## Constructor

``` typescript
new ColorElement(label: string, obj: any, key: string, options?: ColorOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `ColorOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`ColorOptions`)**

Currently there are no options.

<br>

# `Vec2Element`

Two number inputs to represent a 2D Vector with a label.

The fields of the object that is bound need to be of type **`number`**.

## Constructor

``` typescript
new Vec2Element(label: string, obj: any, xKey: string, yKey: string, options?: SliderOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `xKey` | `string` | The name of the field of the object to bind the x value to. |
| `yKey` | `string` | The name of the field of the object to bind the y value to. |
| `options` | `Vec2Options` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`Vec2Options`)**

``` typescript
new SliderElement("label", VARS, "value", {
    help: "",
    xStep: 1,
    yStep: 1
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the vector input. |
| `xStep` | `number` | `1` | The amount to increase and decrease the x value when using the small number input buttons.  |
| `yStep` | `number` | `1` | The amount to increase and decrease the y value when using the small number input buttons.  |

<br>

# `Vec3Element`

Three number inputs to represent a 3D Vector with a label.

The fields of the object that is bound need to be of type **`number`**.

## Constructor

```typescript
new Vec3Element(label: string, obj: any, xKey: string, yKey: string, zKey: string, options?: Vec3Options)
```

| Parameter | Type       | Description                                      |
| --------- | ---------- | ------------------------------------------------ |
| `label`   | `string`   | The label that should be shown for this element. |
| `obj`     | `any`      | The object to bind this element to.              |
| `xKey`    | `string`   | The name of the field of the object to bind the x value to. |
| `yKey`    | `string`   | The name of the field of the object to bind the y value to. |
| `zKey`    | `string`   | The name of the field of the object to bind the z value to. |
| `options` | `Vec3Options` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`Vec3Options`)**

```typescript
new Vec3Element("label", VARS, "xValue", "yValue", "zValue", {
    help: "",
    xStep: 1,
    yStep: 1,
    zStep: 1
})
```

| Option  | Type     | Default | Description                                                   |
| ------- | -------- | ------- | ------------------------------------------------------------- |
| `help`  | `string` | `""`    | A small help text under the vector inputs.                   |
| `xStep` | `number` | `1`     | The amount to increase and decrease the x value.             |
| `yStep` | `number` | `1`     | The amount to increase and decrease the y value.             |
| `zStep` | `number` | `1`     | The amount to increase and decrease the z value.             |

<br>

# `NumberSelectElement`

A dropdown of strings that represent numbers in the background.

The field of the object that is bound needs to be a **`number`**.

## Constructor

``` typescript
new NumberSelectElement(label: string, obj: any, key: string, selectOptions: { [key: number]: string }, options?: NumberSelectOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `selectOptions` | `{ [key: number]: string }` | The available dropdown elements, the key describes the number that is set to the bound field and the string represents the actual text that is shown. |
| `options` | `NumberSelectOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`NumberSelectOptions`)**

``` typescript
new NumberSelectElement("label", VARS, "value", {0: "Zero", 1: "One"} {
    help: "",
    previews: [],
    previewSize: 40,
    hoist: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the dropdown input. |
| `previews` | `string[]` | `[]` | An array of paths or links (anything that can be displayed with an \<img\> through src) to show in front of the option element. If this arrays contains a different number of strings as the amount of items in selectOptions, previews will be ignored. |
| `previewSize` | `number` | `40` | If preview images are provided, the size of the preview images in pixel. |
| `hoist` | `boolean` | `true` | If the dropdown can overlap the container, visual example can be found [here](https://shoelace.style/components/dropdown#hoisting). |

<br>

# `TextSelectElement`

A dropdown of strings that represent string in the background.

The field of the object that is bound needs to be a **`string`**.

## Constructor

``` typescript
new TextSelectElement(label: string, obj: any, key: string, selectOptions: { [key: string]: string }, options?: NumberSelectOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `selectOptions` | `{ [key: string]: string }` | The available dropdown elements, the key describes the string that is set to the bound field and the string represents the actual text that is shown. |
| `options` | `TextSelectOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`TextSelectOptions`)**

``` typescript
new TextSelectElement("label", VARS, "value", {"zero": "Zero", "one": "One"} {
    help: "",
    previews: [],
    previewSize: 40,
    hoist: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `help` | `string` | `""` | A small help text under the dropdown input. |
| `previews` | `string[]` | `[]` | An array of paths or links (anything that can be displayed with an \<img\> through src) to show in front of the option element. If this arrays contains a different number of strings as the amount of items in selectOptions, previews will be ignored. |
| `previewSize` | `number` | `40` | If preview images are provided, the size of the preview images in pixel. |
| `hoist` | `boolean` | `true` | If the dropdown can overlap the container, visual example can be found [here](https://shoelace.style/components/dropdown#hoisting). |

<br>

# `TextureElement`

An image upload that represents a Blob in the background.

The field of the object that is bound needs to be a **`Blob | null`** and can either have a image or be null (lets the user upload an image).

> The old `TextureElement` with a binding to a dataURL string is `DataURLTextureElement`, it still exists for backward compatibility, but it is not recommended to use it. The `DataURLTextureElement` is exactly the same as the current `TextureElement`, except that the field of the object that is bound need to be a dataURL string or the empty string.

## Constructor

``` typescript
new TextureElement(label: string, obj: any, key: string, options?: TextureOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `obj` | `any` | The object to bind this element to. |
| `key` | `string` | The name of the field of the object to bind to. |
| `options` | `TextureOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`TextureOptions`)**

``` typescript
new TextureElement("label", VARS, "value", {
    size: 80,
    onTextureAdded = () => {},
    onTextureRemoved = () => {}
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `size` | `number` | `80` | The width and height in pixels of the texture preview. |
| `onTextureAdded` | `() => void` | `() => {}` | Function to get called when a texture is uploaded. |
| `onTextureRemoved` | `() => void` | `() => {}` | Function to get called when a texture is removed. |

## Methods

### `hasTexture(): boolean`

Has this element a texture currently or is it empty.

**Returns:** `boolean` - If a texture is present.

### `updateBlob(): void`

Updates the image source from the bound object.

> Note: This does not trigger an `onChange` and this method is fairly expensive, so only use when the bound object's blob changed.

<br>

# `ButtonElement`

A simple button element to trigger a callback when clicked. It does not bind to any object but instead takes a function to invoke.

## Constructor

```typescript
new ButtonElement(label: string, onClick: () => void, options?: ButtonOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The text to display on the button. |
| `onClick` | `() => void` | The function to invoke when the button is clicked. |
| `options` | `ButtonOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`ButtonOptions`)**

``` typescript
new ButtonElement("Button", () => { console.log("Click!") } {
    variant: "default",
    outline: false,
    pill: false,
    prefixIcon: "",
    sufficIcon: "",
    iconLibrary: ""
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `variant` | `Shoelace variant` | `default` | Changes the color of the button based on the Shoelace variant found [here](https://shoelace.style/components/button#variants). |
| `outline` | `boolean` | `false` | Renders the button with only an outline instead of filled with color. |
| `pill` | `boolean` | `false` | Renders the button as a pill button with rounded off sides. |
| `prefixIcon` | `string` | `""` | Name of the icon to be shown before the text. If left empty, no icon will be shown. |
| `suffixIcon` | `string` | `""` | Name of the icon to be shown after the text. If left empty, no icon will be shown. |
| `iconLibrary` | `string` | `""` | Name of the icon library to be used by the prefix and suffic icons. Find more information [here](https://shoelace.style/components/icon/#icon-libraries). |

## Methods

### `setLoading(loading: boolean): void`

Sets if the button should be loading or not. This disables the button and shows a loading spinner.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `loading` | `boolean` | Make the button loading. |

<br>

### `setDisabled(disabled: boolean): void`

Sets if the button should be disabled or not. This disables the button and makes it unclickable.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `disabled` | `boolean` | Make the button disabled. |

<br>

# `ButtonSelectElement`

A dropdown of buttons that represent strings in the background. It does not bind to any object but instead takes a function to invoke.

## Constructor

``` typescript
new ButtonSelectElement(label: string, selectOptions: { [key: string]: string }, onClick: (key: string) => void, options?: ButtonSelectOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `label` | `string` | The label that should be shown for this element |
| `selectOptions` | `{ [key: string]: string }` | The available dropdown elements, the key describes the string that is passed to the onClick function and the string represents the actual text that is shown. |
| `onClick` | `(key: string) => void` | The function to invoke when a button is clicked. The key parameter is the key fromthe selectOptions. |
| `options` | `ButtonSelectOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`ButtonSelectOptions`)**

``` typescript
new ButtonSelectOptions("label", {"zero": "Zero", "one": "One"} {
    variant: "default",
    outline: true,
    pill: false,
    previews: [],
    previewSize: 40,
    hoist: true
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `variant` | `Shoelace variant` | `default` | Changes the color of the button based on the Shoelace variant found [here](https://shoelace.style/components/button#variants). |
| `outline` | `boolean` | `true` | Renders the button with only an outline instead of filled with color. |
| `pill` | `boolean` | `false` | Renders the button as a pill button with rounded off sides. |
| `previews` | `string[]` | `[]` | An array of paths or links (anything that can be displayed with an \<img\> through src) to show in front of the option element. If this arrays contains a different number of strings as the amount of items in selectOptions, previews will be ignored. |
| `previewSize` | `number` | `40` | If preview images are provided, the size of the preview images in pixel. |
| `hoist` | `boolean` | `true` | If the dropdown can overlap the container, visual example can be found [here](https://shoelace.style/components/dropdown#hoisting). |

<br>

# `LabelElement`

A simple label element that displays text. This element is purely for display purposes and does not bind to any object or field.

## Constructor

```typescript
new LabelElement(text: string, options?: LabelOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `text` | `string` | 	The text to display in the label. |
| `options` | `LabelOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`LabelOptions`)**

``` typescript
new LabelElement("Label", {
    block: false,
    newLine: true,
    bold: false,
    italic: false
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `block` | `boolean` | `false` | Renders the label in block format for longer texts. |
| `newLine` | `boolean` | `true` | Renders a break html element at the end. |
| `bold` | `boolean` | `false` | Renders the text bold. |
| `italic` | `boolean` | `false` | Renders the text bold. |

<br>

# `SeperatorElement`

A simple horizontal seperator line. This element is purely for design purposes and does not bind to any object or field.

## Constructor

```typescript
new SeperatorElement(options?: SeperatorOptions)
```

| Paramater | Type | Description |
| --------- | ---- | ----------- |
| `options` | `SeperatorOptions` | _(Optional)_ Configuration options to customize the element. |

<br>

**Configuration Options (`SeperatorOptions`)**

``` typescript
new SeperatorElement({
    width: 1
})
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `width` | `number` | `1` | The width of the seperator line in pixels. |