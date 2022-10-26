[@chili-publish/publisher-interface](Home.md) / Exports

# @chili-publish/publisher-interface

## Table of contents

### Classes

- [PublisherInterface](PublisherInterface.md)

### Type Aliases

- [EditorObjectAlias](#editorobjectalias)
- [buildOptions](#buildoptions)

## Type Aliases

### EditorObjectAlias

🏗️ **EditorObjectAlias**: `Object`

An alias for the editorObject

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AddListener` | [`PublisherInterface`](PublisherInterface.md)[``"addListener"``] |
| `Alert` | [`PublisherInterface`](PublisherInterface.md)[``"alert"``] |
| `ClearAssetSubjectInfo` | [`PublisherInterface`](PublisherInterface.md)[``"clearAssetSubjectInfo"``] |
| `ClearFrameSubjectArea` | [`PublisherInterface`](PublisherInterface.md)[``"clearFrameSubjectArea"``] |
| `ExecuteFunction` | [`PublisherInterface`](PublisherInterface.md)[``"executeFunction"``] |
| `GetAssetSubjectInfo` | [`PublisherInterface`](PublisherInterface.md)[``"getAssetSubjectInfo"``] |
| `GetDirtyState` | [`PublisherInterface`](PublisherInterface.md)[``"getDirtyState"``] |
| `GetFrameSnapshot` | [`PublisherInterface`](PublisherInterface.md)[``"getFrameSnapshot"``] |
| `GetFrameSubjectArea` | [`PublisherInterface`](PublisherInterface.md)[``"getFrameSubjectArea"``] |
| `GetNumPages` | [`PublisherInterface`](PublisherInterface.md)[``"getNumPages"``] |
| `GetObject` | [`PublisherInterface`](PublisherInterface.md)[``"getObject"``] |
| `GetPageSnapshot` | [`PublisherInterface`](PublisherInterface.md)[``"getPageSnapshot"``] |
| `GetSelectedPage` | [`PublisherInterface`](PublisherInterface.md)[``"getSelectedPage"``] |
| `GetSelectedPageName` | [`PublisherInterface`](PublisherInterface.md)[``"getSelectedPageName"``] |
| `NextPage` | [`PublisherInterface`](PublisherInterface.md)[``"nextPage"``] |
| `PreviousPage` | [`PublisherInterface`](PublisherInterface.md)[``"previousPage"``] |
| `RemoveListener` | [`PublisherInterface`](PublisherInterface.md)[``"removeListener"``] |
| `SetAssetSubjectInfo` | [`PublisherInterface`](PublisherInterface.md)[``"setAssetSubjectInfo"``] |
| `SetFrameSubjectArea` | [`PublisherInterface`](PublisherInterface.md)[``"setFrameSubjectArea"``] |
| `SetProperty` | [`PublisherInterface`](PublisherInterface.md)[``"setProperty"``] |
| `SetSelectedPage` | [`PublisherInterface`](PublisherInterface.md)[``"setSelectedPage"``] |
| `SetVariableIsLocked` | [`PublisherInterface`](PublisherInterface.md)[``"setVariableIsLocked"``] |

#### Defined in

[PublisherInterface.ts:633](https://github.com/chili-publish/publisher-interface/blob/9d50008/src/PublisherInterface.ts#L633)

___

### buildOptions

Ƭ **buildOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `events?` | `string` \| { `func?`: (`targetId`: `string`) => `void` ; `name`: `string`  }[] | Pass in an array of events that will be auto-added via `addListener()` |
| `penpalDebug?` | `boolean` | If true, the underlining library penpal will log debug info in the console. Useful for debugging connection issues. |
| `timeout?` | `number` | If not null, the number of milliseconds to wait for a connection to iframe before throwing an exception. |

#### Defined in

[PublisherInterface.ts:111](https://github.com/chili-publish/publisher-interface/blob/9d50008/src/PublisherInterface.ts#L111)
