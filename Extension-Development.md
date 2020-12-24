> This article is WIP, expect incomplete details

# Extension Development

Extensions allows the program to accommodate/enhance specific usage patterns that otherwise does not make sense being a part of the main program. To this end the program fulfills the role of a platform, offering services and hosts components provided by the extensions

## Extension Anatomy

An extension is comprised of an ES6 or UMD module, and an optional CSS stylesheet
* All extensions are loaded via the [inconel](https://github.com/unreadable-code/inconel) dynamic extension loading library
* To store state that lives beyond that of UI components and communicate with other components, the extension is expected to create `services`
* To affect changes in the UI, an extension may export its own ReactJS `components`

## Composition

Composition refers to the addition of UI components to the program
* All components are expected to be ReactJS components
* The program exposes its React instance at the global namespace
* Components are permitted access to services which they've requested in their definitions
* Properties are passed to components props by their definitions
* Components comes in three flavors

### Menus

The top level buttons including `filtering`, `thumbnails`, and `ordering` are considered "Menus"
* Menus are offered full control over all preferences of the program
* A menu's lifespan is restricted to its visibility

### Modes

A mode is a top level activity. The `gallery` & `stage` are builtin modes
* It is guaranteed that only one mode is presented at any given time

### Extras

Extras allows extensions to add components above a mode as a floating control
* While not required, these should be absolute positioned for predictable placements

## Replacement

> WIP: Not yet available, This is still being designed

## Managing Focus

Extension components must observe the following guidelines on how to acquire and react to focus loss in order to ensure they behave intuitively when a user stops interacting with them.

> WIP: Not yet available, This is still being designed

## Bundling

To improve load speed and reduce bandwidth usage in distribution, it is recommended all extensions are bundled with a modern bundler such as Webpack or Rollup

For Webpack users, checkout the [config builder used for this project](https://github.com/unreadable-code/webpack-config-builder)

## Good Practices

* CSS Namespacing - It is recommended that all styles declared by your extension be qualified by one "root" class bearing some abbreviated version of your extension's name. This minimizes the likelihood that styles between extensions will interact with each other.