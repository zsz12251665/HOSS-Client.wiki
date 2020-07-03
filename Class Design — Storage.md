![Storage](svgs/Storage.svg)

# Storage

## Private Types

| Type        | Name                |
| ----------- | ------------------- |
| `QSettings` | [storage](#storage) |

## Private Functions

| Type   | Name                            |
| ------ | ------------------------------- |
| `void` | [backup](#void-storagebackup)() |

## Public Functions

| Type   | Name                                                                                          |
| ------ | --------------------------------------------------------------------------------------------- |
|        | [Storage](#storagestorageconst-qstring-filename--%22storage%22)(const QString filename = "storage") |
|        | [~Storage](#storagestorage)()                                                                 |
| `void` | [push_back](#void-storagepush_backcheckitem-item)(CheckItem *item)                            |
| `void` | [refresh](#void-storagerefreshconst-checkitem-item)(const CheckItem *item)                    |

## Detailed Description

Storage is a class which implements the functions contacting with the server for remote tasks such as uploading remote homework files and fetching remote homework list from the server.

### Member Type Documentation

#### [QSettings](https://doc.qt.io/qt-5/qsettings.html) Storage::storage

The local storage file of the item list.

### Member Function Documentation

#### Storage::Storage(const [QString](https://doc.qt.io/qt-5/qstring.html) filename = "storage")

Construct a [Storage](#storage) with file name the local storage `filename`.

#### Storage::~Storage()

Destroy the [Storage](#storage), deleting all its members.

#### void Storage::backup()

Export the item list to local storage file. In fact, it overrides the local file records with the current list.

<!-- CheckItem link -->
#### void Storage::push_back([CheckItem]() *item)

The function is an overload of the corresponding function in `QVector` which inserts a new element at the end of the array. The overload connect the `editEvent(CheckItem*)` signal of `CheckItem` with `refresh(CheckItem*)` function.

<!-- CheckItem link -->
#### void Storage::refresh(const [CheckItem]() *item)

Sync single item with local storage. In other words, update the given record in the local storage.
