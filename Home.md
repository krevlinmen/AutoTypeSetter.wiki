# Documentation

## How the program works?

1. Select a folder (see [selectAllFiles](#Main-Properties)) containing the files we want, including:

   - Image Files `.png` `.jpg` `.jpeg` `.psd` `.psb`

   - A text file `.txt`, containing all the text to insert in the images.

2. The program read the text file, recognizing [Page Identifiers](#Main-Properties). Each time a page is identified, the text below is saved in memory. If not a single page was identified, the program does absolutely nothing.

   - In case you have a image open, and selected **ONLY** a text file, everything in the file is used.

3. The program starts to open every image file and does the following:

   - If [disableStarterLayer](#Main-Properties) is `false`, layers in [starterLayerFormats](#Main-Properties) will be created, and formatted.

   - A [groupLayer](#Main-Properties) will be created _OR_ selected (see [alwaysCreateGroup](#Main-Properties))

   - For each text line saved for this page, a text layer will be created inside the folder. It will be formatted as in [defaultTextFormat](#Main-Properties) _OR_ one of the [customTextFormats](#Main-Properties) objects, if this line is identified the [lineIdentifierPrefix](#Text-Properties). If a line starts with [ignoreCustomWith](#Main-Properties), the line will **ALWAYS** be formatted as in [defaultTextFormat](#Main-Properties).

## Configuration File

The configuration file is a `JSON` file, used in the program to save external user options. Here is a [Example File](#Example-Configuration-File) or you can open the default configuration file given to see how things are organized.

## Main Properties

| Property                 |                Type                |       Default       | Description                                                                                                                                                                                                                                                                                                                                    |
| :----------------------- | :--------------------------------: | :-----------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pageIdentifierPrefix     |               string               |       `">>"`        | Used in the beginning of a line text (ignoring spaces), to identify a new page. A blank string `""` will deactivate this.                                                                                                                                                                                                                      |
| pageIdentifierSuffix     |               string               |        `""`         | Used in the end of a line text (ignoring spaces), to identify a new page. A blank string `""` will deactivate this.                                                                                                                                                                                                                            |
| prioritizePSD            |              boolean               |       `false`       | When ambiguous files are selected _(Example: `01.png` and `1.psd`)_, we select the file to use based on a list of priorities based on file extensions: `'.png', '.jpg', '.jpeg', '.psd', '.psb'`. When `prioritizePSD` is _true_, we will prioritize the PSD and PSB files                                                                     |
| selectAllFiles           |              boolean               |       `false`       | Instead of selecting a folder containing files, select all files you want, including the text file.                                                                                                                                                                                                                                            |
| alwaysCreateGroup        |              boolean               |       `false`       | If this is true, it will **ALWAYS** create a folder by the name in [groupLayer.name](#Main-Properties). If false, it will create only if it doesn't exists yet.                                                                                                                                                                                |
| ignoreCustomWith         |               string               |        `""`         | A line starting with this, will **ALWAYS** be formatted as in [defaultTextFormat](#Main-Properties). A blank string `""` or omission will deactivate this.                                                                                                                                                                                     |
| columnGroup              |              boolean               |       `false`       | If `true`, every column of text, will be in a separated group.                                                                                                                                                                                                                                                                                 |
| disableStarterLayer      |              boolean               |       `true`        | Disable `starterLayerFormats` functions.                                                                                                                                                                                                                                                                                                       |
| disableCustomTextFormats |              boolean               |       `true`        | Disable `customTextFormats` functions.                                                                                                                                                                                                                                                                                                         |
| docResolution            |               number               |         `0`         | After the text is inserted, the file is converted to this resolution. Only positive integers allowed. If omitted, or zero `0`, the program will ask you if you want to change, only if opening a file with a different resolution from others.                                                                                                 |
| docColorMode             |               string               |        `""`         | After the text is inserted, the file is converted to this color mode, for example _"GRAYSCALE"_ or _"RGB"_. To see the options available, check your [Photoshop JavaScript Scripting](https://www.adobe.com/devnet/photoshop/scripting.html) document, and search for _DocumentMode_. Omit, or use a blank string `""` to not change anything. |
| docColorProfile          |               string               |        `""`         | After the text is inserted, the file is converted to this color profile, for example _"Dot Gain 15%"_ or _"Adobe RGB (1998)"_. Omit, or use a blank string `""` to not change anything.                                                                                                                                                        |
| groupLayer               |    [LFO](#Layer-Format-Object)     | `{ name: "Types" }` | This [LFO object](#Layer-Format-Object) will control how the folder layer is formatted. If it have no name, it will use the default one. If a property is not included, it will use default ones from [Common Properties](#Common-Properties).                                                                                                 |
| defaultTextFormat        |    [LFO](#Layer-Format-Object)     |        `{}`         | This [LFO object](#Layer-Format-Object) will control how the text will be formatted as default. If a property is not included, it will use default ones from [Common Properties](#Common-Properties) and [Text Properties](#Text-Properties).                                                                                                  |
| customTextFormats        | Array<[LFO](#Layer-Format-Object)> |        `[]`         | This is an array `[]` containing one or more [LFO objects](#Layer-Format-Object). Control specific text formats to automatically be used.                                                                                                                                                                                                      |
| starterLayerFormats      | Array<[LFO](#Layer-Format-Object)> |        `[]`         | This is an array `[]` containing one or more [LFO objects](#Layer-Format-Object). Control layers that will be automatically created as the program runs.                                                                                                                                                                                       |

## Layer Format Object

This can be used in `defaultTextFormat`, `customTextFormats`, `starterLayerFormats` and `groupLayer` properties from the configuration file.

### Common Properties

| Property                |  Type   |     Default      | Description                                                                                                                           |
| :---------------------- | :-----: | :--------------: | :------------------------------------------------------------------------------------------------------------------------------------ |
| name                    | string  | `"Default Name"` | The layer name.                                                                                                                       |
| visible                 | boolean |      `true`      | If the layer will be visible or not.                                                                                                  |
| opacity                 | number  |      `100`       | Layer opacity. Range from 0 to 100.                                                                                                   |
| grouped                 | boolean |     `false`      | Layer clipping mask. **Don't work on folders.**                                                                                       |
| blendMode               | number  |       `""`       | Layer blend mode. See [Blend Mode Options](#Blend-Mode-Options) for options. Omit, or use a blank string `""` to not change anything. |
| allLocked               | boolean |     `false`      | Completely block settings and contents of the layer. Will deactivate all 3 below.                                                     |
| transparentPixelsLocked | boolean |     `false`      | Edit only opaque portions of the layer.                                                                                               |
| pixelsLocked            | boolean |     `false`      | Pixels can't be edited (with a Paint Brush for example).                                                                              |
| positionLocked          | boolean |     `false`      | Layer can't be moved.                                                                                                                 |

### Text Properties

Can only be used in `defaultTextFormat` and `customTextFormats` from the configuration file. If both **lineIdentifierPrefix** and **lineIdentifierSuffix** are equal `""` or omitted in a `customTextFormats` object, **the object is deactivated entirely**.

| Property             |  Type   | Default | Description                                                                                                                                                                                                                        |
| :------------------- | :-----: | :-----: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| lineIdentifierPrefix | string  |  `""`   | Can only be used in `customTextFormats`. A blank string `""` or omission will deactivate this. Identifies the type of formatting to use in a line of text. Will be ignored if `ignoreCustomWith` identifier was found before this. |
| lineIdentifierSuffix | string  |  `""`   | Can only be used in `customTextFormats`. A blank string `""` or omission will deactivate this.                                                                                                                                     |
| size                 | integer |   `0`   | Font size. Omit, or use a zero `0` to not change anything.                                                                                                                                                                         |
| font                 | string  |  `""`   | Font name. Omit, or use a blank string `""` to not change anything.                                                                                                                                                                |
| color                | string  |  `""`   | Text color in hexadecimal notation, for example: `"#FF0066"`. Omit, or use a blank string `""` to not change anything.                                                                                                             |
| boxText              | boolean | `false` | If true, a TextBox will be used instead of a PointText.                                                                                                                                                                            |
| hyphenation          | boolean | `false` | If true, long words will use hyphens to wrap to the line below, when reaching the box bounds. Not useful if used with boxText being `false`.                                                                                       |
| justification        | string  |  `""`   | Text justification. See [Justification Options](#Justification-Options) for options. Omit, or use a blank string `""` to not change anything.                                                                                      |
| language             | string  |  `""`   | Text language, useful for auto-wrapping. See [Language Options](#Language-Options) for options. Omit, or use a blank string `""` to not change anything.                                                                           |
| antiAlias            | string  |  `""`   | Method used to smooth text edges. See [Anti Alias Options](#Anti-Alias-Options) for options. Omit, or use a blank string `""` to not change anything.                                                                              |
| capitalization       | string  |  `""`   | Force a capitalization method. [Capitalization Options](#Capitalization-Options) for options. Omit, or use a blank string `""` to not change anything.                                                                             |

### Starter Layer Properties

Can only be used in `starterLayerFormats` from the configuration file.

| Property          |  Type   | Default | Description                                                                  |
| :---------------- | :-----: | :-----: | :--------------------------------------------------------------------------- |
| duplicate         | boolean | `false` | Is a duplicate from layer below/before. Can only be used from the 2 layer.   |
| isBackgroundLayer | boolean | `false` | Turn this layer the background layer. Will override a lot of configurations. |

## Property Options

### Justification Options

- CENTER
- CENTERJUSTIFIED
- FULLYJUSTIFIED
- LEFT
- LEFTJUSTIFIED
- RIGHT
- RIGHTJUSTIFIED

### Language Options

- BRAZILLIANPORTUGUESE
- CANADIANFRENCH
- DANISH
- DUTCH
- ENGLISHUK
- ENGLISHUSA
- FINNISH
- FRENCH
- GERMAN
- ITALIAN
- NORWEGIAN
- NYNORSKNORWEGIAN
- OLDGERMAN
- PORTUGUESE
- SPANISH
- SWEDISH
- SWISSGERMAN

### Blend Mode Options

- NORMAL
- DISSOLVE
- DARKEN
- MULTIPLY
- COLORBURN
- LINEARBURN
- LIGHTEN
- SCREEN
- COLORDODGE
- LINEARDODGE
- OVERLAY
- SOFTLIGHT
- HARDLIGHT
- VIVIDLIGHT
- LINEARLIGHT
- PINLIGHT
- HARDMIX
- DIFFERENCE
- EXCLUSION
- SUBTRACT
- DIVIDE
- HUE
- SATURATION
- COLORBLEND
- LUMINOSITY
- PASSTHROUGH

### Anti Alias Options

- NONE
- SHARP
- SMOOTH
- CRISP
- STRONG

### Capitalization Options

- NORMAL
- ALLCAPS
- SMALLCAPS

### Example Configuration File

This is a commented configuration file as example. **But remember, `.JSON` files CAN'T have comments.**

```javascript
{
  // These 3 Configurations determine how we will identify
  // a new 'page' in your .txt file:

  pageIdentifierPrefix: "[",
  pageIdentifierSuffix: "]",
    // This example will identify lines like:
    // [1]
    // [02]
    //  [ 30 ]
    // And will try to find files like
    // "01.png", "2.psd", "30.jpeg" to insert this text into


  prioritizePSD: false, // Prioritize '.psd' and '.psb' over the other files
  // If have ambiguous files selected like "01.png" and "1.psd"
  // There is a order of priorities, that is:
  // '.psd', '.psb', '.png',  '.jpg', '.jpeg'  OR
  // '.png', '.jpg', '.jpeg', '.psd', '.psb'


  selectAllFiles: false,  // With this, you select every file manually, rather than a folder
  alwaysCreateGroup: false, // With this, it will always create a folder named by 'groupLayer.name' below

  groupLayer: {
    name: "Types",   // Folder name
    visible: false,  // Visibility of the layer
  },

  defaultTextFormat: {
    size: 16,                          // Font size
    font: "CCWildWordsInt Regular",    // Font name
    boxText: true,                     // A TextBox instead of a PointText
    justification: "CENTER",           // Justification
    visible: true,                     // Visibility of the layer
    language: "BRAZILLIANPORTUGUESE",  // Language
  },



  ignoreCustomWith: ".", // Lines starting with this, will always be formatted as default

  customTextFormats: [   // You can Add as much 'Layer Format Object's as you want
    {
      // Necessary:
      lineIdentifierPrefix: "#", // Lines starting with this, will be formatted as following

      // Optional:
      // Everything not included will be formatted as in 'defaultTextFormat'
      size: 12,
      font: "Chinacat",
      boxText: false
    }
  ]
}
```
