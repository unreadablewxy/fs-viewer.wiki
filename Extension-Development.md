> This article is WIP, expect incomplete details

# Extension Development

Extensions allows the program to accommodate/enhance specific usage patterns that otherwise does not make sense being a part of the main program. To this end the program fulfills the role of a platform, offering services and hosts components provided by the extensions

## Extension Anatomy

An extension is comprised of an ES6 or UMD module and optional CSS stylesheets
* All extensions are loaded via the [inconel](https://github.com/unreadable-code/inconel) dynamic extension loading library
  * For requirements of an extension's module, see the [Extension interface](https://github.com/unreadable-code/inconel/blob/main/src/types.ts)
  * For properties specific to this project, see the [Project Specific Extension interface](https://github.com/unreadablewxy/fs-viewer/blob/master/src/extension.ts)
* To store state that lives beyond that of UI components and communicate with other components, the extension is expected to create `services`
* To affect changes in the UI, an extension may export its own ReactJS `components`
* Asset loading is currently not supported, please do not attempt to make assumptions about placement for your files

## Services

Services are the longest living modules exported by an extension, they interact with components upon request, but it is completely normal for one to be used by none.

[See ServiceClass](https://github.com/unreadable-code/inconel/blob/main/src/service/index.ts)

### Builtin services

The application offers several "builtin" services that allows your extension to extend the behaviors of the application

#### [Browsing](../../blob/master/src/browsing.ts#L43)
* Centralizes file ordering, filtering, and selection

#### [Tagging](../../blob/master/src/tag/service.ts#L18)
* Controls tag assignment, creation, modification, and deletion
* Performs caching and debouncing to eliminate unnecessary disk usage

#### [IPC](../../blob/master/src/ipc.ts#L32)
* A unix domain socket factory
* Allows your extension to form a connection to another program on the same machine

#### [Reader](../../blob/master/src/reader.ts)
* Permits implementation of line by line file parsing via a reduction algorithm
* Also exposes the platform specific path joining function

#### [Preference](../../blob/master/src/application/preference-service.ts)
* An event emitter that triggers whenever application preferences changes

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