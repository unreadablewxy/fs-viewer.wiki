> This article is WIP, expect incomplete details

The program acts like a platform, offering services and incorporating their components into its own. But ultimately seeing the extensions as foreign actors to be compartmentalized them from each other and itself

## Extension Anatomy

An extension is comprised of an ES6 or UMD module, and an optional CSS stylesheet
* An extension is expected to export a `start` function, which is called after its module is loaded
* An extension may export a list of services it requires, these are then passed to the `start` function
* To affect changes in the UI, an extension may export several components that will then be embedded at various locations throughout the program

## Composition

Composition refers to the addition of UI components to the program
* All components are expected to be React components
* The program exposes its react instance at the global namespace, so please do not import your own
* Depending on the kind of component, the program offers different props relevant to its context

### Menus

The top level buttons including `filtering`, `thumbnails, and `ordering` are considered "Menus"
* Components are offered full control over all preferences of the program

### Stage Extras

These ephemeral components, placed at the topmost layer of stage mode
* These can be used to display information about the image focused
* Components are given the full path of the currently shown file

## Replacement

> WIP: Not yet available, This is still being designed

## Bundling

To improve load speed and reduce bandwidth usage in distribution, it is recommended all extensions are bundled with a modern bundler such as Webpack or Rollup

For Webpack users, checkout the [config builder used for this project](https://github.com/unreadable-code/webpack-config-builder)

## Good Practices

* CSS Namespacing - It is recommended that all styles declared by your extension be qualified by one "root" class bearing some abbreviated version of your extension's name. This minimizes the likelihood that styles between extensions will interact with each other.