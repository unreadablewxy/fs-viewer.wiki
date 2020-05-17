> This article is WIP, expect incomplete details

Extensions allows the program to accommodate/enhance specific usage patterns that otherwise does not make sense being a part of the main program. To this end the program fulfills the role of a platform, offering services and hosts components provided by the extensions

## Extension Anatomy

An extension is comprised of an ES6 or UMD module, and an optional CSS stylesheet
* The main module is expected to export a `start` function, which is called immediately after loading
* An extension may export a list of services names required by the `start` function
* To affect changes in the UI, an extension may export its own ReactJS components

## Composition

Composition refers to the addition of UI components to the program
* All components are expected to be ReactJS components
* The program exposes its React instance at the global namespace
* Depending on the kind of component, the program offers different props relevant to its context

### Menus

The top level buttons including `filtering`, `thumbnails`, and `ordering` are considered "Menus"
* Menus are offered full control over all preferences of the program
* A menu's lifespan is restricted to its visibility

### Stage Extras

These ephemeral components are placed at the topmost layer of stage mode
* They can be used to display information about the image focused
* Components are given the full path of the currently shown file

## Replacement

> WIP: Not yet available, This is still being designed

## Managing Focus

Extension components must observe the following guidelines on how to acquire and react to focus loss in order to ensure they behave intuitively when a user stops interacting with them.

> WIP: Not yet available, This is still being designed

## Stateful Extensions

An extension is considered "stateful" if it shares and possibly persists data between mounts of its components. While this is a perfectly acceptable thing to do, the following recommendations will ensure components are testable & stable.

> WIP: Not yet available, This is still being designed

## Bundling

To improve load speed and reduce bandwidth usage in distribution, it is recommended all extensions are bundled with a modern bundler such as Webpack or Rollup

For Webpack users, checkout the [config builder used for this project](https://github.com/unreadable-code/webpack-config-builder)

## Good Practices

* CSS Namespacing - It is recommended that all styles declared by your extension be qualified by one "root" class bearing some abbreviated version of your extension's name. This minimizes the likelihood that styles between extensions will interact with each other.