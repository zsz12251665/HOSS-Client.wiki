![CheckItem](svgs/CheckItem.svg)

# CheckItem

## Protected Types

| Type             | Name                  |
| ---------------- | --------------------- |
| `Ui::CheckItem*` | [ui](#uicheckitem-ui) |

## Private Types

| Type      | Name                                 |
| --------- | ------------------------------------ |
| `int`     | [id](#int-checkitemid)               |
| `QString` | [title](#qstring-checkitemtitle)     |
| `QDate`   | [deadline](#qdate-checkitemdeadline) |
| `bool`    | [checked](#bool-checkitemchecked)    |

## Public Types

| Type   | Name                                                            |
| ------ | --------------------------------------------------------------- |
| `enum` | [ShowState](#enum-checkitemshowstate){NONE, LOCAL, REMOTE, ALL} |

## Protected Functions

| Type   | Name                                                                          |
| ------ | ----------------------------------------------------------------------------- |
| `void` | [setTitle](#void-checkitemsettitleconst-qstring-value)(const QString value)   |
| `void` | [setDeadline](#void-checkitemsetdeadlineconst-qdate-value)(const QDate value) |

## Public Functions

| Type                | Name                                                                                                                                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                     | [CheckItem](#checkitemcheckitemconst-int-id-const-qstring-title-const-qdate-deadline-const-bool-checked-qwidget-parent--nullptr)(const int id, const QString title, const QDate deadline, const bool checked, QWidget *parent = nullptr) |
|                     | [~CheckItem](#checkitemcheckitem)()                                                                                                                                                                                                      |
| `int`               | [getId](#int-checkitemgetid-const)() const                                                                                                                                                                                               |
| `QString`           | [getTitle](#qstring-checkitemgettitle-const)() const                                                                                                                                                                                     |
| `QDate`             | [getDeadline](#qdate-checkitemgetdeadline-const)() const                                                                                                                                                                                 |
| `virtual ShowState` | *[getShowState](#showstate-checkitemgetshowstate-const-abstract-virtual)*() const = 0                                                                                                                                                    |
| `bool`              | [isDeleted](#bool-checkitemisdeleted-const)() const                                                                                                                                                                                      |
| `bool`              | [isExpired](#bool-checkitemisexpired-const)() const                                                                                                                                                                                      |
| `bool`              | [isFinished](#bool-checkitemisfinished-const)() const                                                                                                                                                                                    |
| `virtual bool`      | *[isRemote](#bool-checkitemisremote-const-abstract-virtual)*() const = 0                                                                                                                                                                 |
| `void`              | [setChecked](#void-checkitemsetcheckedconst-bool-value)(const bool value)                                                                                                                                                                |

## Private Slots

| Type           | Name                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------- |
| `void`         | [enterEvent](#void-checkitementereventqevent-slot)(QEvent*) override                        |
| `void`         | [leaveEvent](#void-checkitemleaveeventqevent-slot)(QEvent*) override                        |
| `virtual void` | *[on_button_check_clicked](#void-checkitemon_button_check_clicked-abstract-virtual-slot)*() |

## Public Slots

| Type   | Name                                   |
| ------ | -------------------------------------- |
| `void` | [remove](#void-checkitemremove-slot)() |

## Signals

| Type   | Name                                                              |
| ------ | ----------------------------------------------------------------- |
| `void` | [editEvent](#void-checkitemediteventcheckitem-signal)(CheckItem*) |

## Detailed Description

CheckItem is a class which implements functions for a single task item. For example, it can tell whether the task is finished and modify the information of the task like title and deadline. It derives two subclasses [LocalItem](#localitem) and [RemoteItem](#remoteitem).

### Member Type Documentation

#### Ui::CheckItem *ui

The UI pointer of the CheckItem, with the same structure as the tree structure of UI widgets.

#### int CheckItem::id

The index of the item in the item list.

#### [QString](https://doc.qt.io/qt-5/qstring.html) CheckItem::title

The name or the title of task (or homework).

#### [QDate](https://doc.qt.io/qt-5/qdate.html) CheckItem::deadline

The date of deadline (including the date) of task (or homework).

#### bool CheckItem::checked

A variable showing whether the task (or homework) is completed.

#### enum CheckItem::ShowState

The show state is the selector when the item can be shown. The following state values are possible:

| Constant                     | Value | Description                                                   |
| ---------------------------- | ----- | ------------------------------------------------------------- |
| CheckItem::ShowState::NONE   | 0     | The item will not be shown no matter what kinds are selected. |
| CheckItem::ShowState::LOCAL  | 1     | The item will be shown only when local items are selected.    |
| CheckItem::ShowState::REMOTE | 2     | The item will be shown only when remote items are selected.   |
| CheckItem::ShowState::ALL    | 3     | The item will be shown no matter what kinds are selected.     |

### Member Function Documentation

#### CheckItem::CheckItem(const int id, const [QString](https://doc.qt.io/qt-5/qstring.html) title, const [QDate](https://doc.qt.io/qt-5/qdate.html) deadline, const bool checked, [QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [CheckItem](#checkitem) with id number `id`, task name `title`, deadline date `deadline`, completed status `checked` and parent node `parent` and initialize UI (especially the value labels).

#### CheckItem::~CheckItem()

Destroy the [CheckItem](#checkitem), deleting all its children.

#### void CheckItem::enterEvent([QEvent](https://doc.qt.io/qt-5/qevent.html)*) `[slot]`

The slot function emitted when the mouse is moved onto the item. Set the background of the item to light blue.

#### void CheckItem::leaveEvent([QEvent](https://doc.qt.io/qt-5/qevent.html)*) `[slot]`

The slot function emitted when the mouse is moved away from the item. Restore the background of the item to transparent.

#### int CheckItem::getId() const

Return the value of [id](#int-checkitemid).

#### [QString](https://doc.qt.io/qt-5/qstring.html) CheckItem::getTitle() const

Return the value of [title](#qstring-checkitemtitle).

#### [QDate](https://doc.qt.io/qt-5/qdate.html) CheckItem::getDeadline() const

Return the value of [deadline](#qdate-checkitemdeadline).

#### [ShowState](#enum-checkitemshowstate) *CheckItem::getShowState*() const `[abstract virtual]`

Return the [ShowState](#enum-checkitemshowstate) of the item. This is an abstract function. **The action depends on the derived class.**

#### bool CheckItem::isDeleted() const

Determine whether the item is removed.

**See also** [remove](#void-checkitemremove-slot)().

#### bool CheckItem::isExpired() const

Determine whether the deadline of the item is before the current date.

**See also** [deadline](#qdate-checkitemdeadline).

#### bool CheckItem::isFinished() const

Return the value of [checked](#bool-checkitemchecked).

#### bool *CheckItem::isRemote*() const `[abstract virtual]`

Determine whether this item is a [RemoteItem](#remoteitem). This is an abstract function. **The action depends on the derived class.** ([RemoteItem](#remoteitem) returns `true` and [LocalItem](#localitem) returns `false`)

#### void CheckItem::setTitle(const [QString](https://doc.qt.io/qt-5/qstring.html) value)

Set `title` as `value` and update UI. [editEvent](#void-checkitemediteventcheckitem-signal)(this) will be emitted when `title` is changed.

**See also** [title](#qstring-checkitemtitle).

#### void CheckItem::setDeadline(const [QDate](https://doc.qt.io/qt-5/qdate.html) value)

Set `deadline` as `value` and update UI. [editEvent](#void-checkitemediteventcheckitem-signal)(this) will be emitted when `deadline` is changed.

**See also** [deadline](#qdate-checkitemdeadline).

#### void CheckItem::setChecked(const bool value)

Set `checked` as `value` and update UI. [editEvent](#void-checkitemediteventcheckitem-signal)(this) will be emitted when `checked` is changed.

**See also** [checked](#bool-checkitemchecked).

#### void *CheckItem::on_button_check_clicked*() `[abstract virtual slot]`

The slot function emitted when the check button is clicked. This is an abstract function. **The action depends on the derived class.**

#### void CheckItem::remove() `[slot]`

Reverse the binary bits of `id` to mark the item deleted. [editEvent](#void-checkitemediteventcheckitem-signal)(this) will be emitted.

The item should be prevent from showing after deleted. Remove a deleted item will restore the deleted status.

#### void CheckItem::editEvent([CheckItem](#checkitem)*) `[signal]`

A signal shows that the item is modified. Emitted when the data members (`title`, `deadline`, `checked`) are changed or the item is deleted.

# LocalItem

## Public Functions

| Type        | Name                                                                                                                                                                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|             | [LocalItem](#localitemlocalitemconst-int-id-const-qstring-title-const-qdate-deadline-const-bool-checked--false-qwidget-parent--nullptr)(const int id, const QString title, const QDate deadline, const bool checked = false, QWidget* = nullptr) |
|             | [~LocalItem](#localitemlocalitem)()                                                                                                                                                                                                             |
| `ShowState` | [getShowState](#showstate-localitemgetshowstate-const)() const override                                                                                                                                                                          |
| `bool`      | [isRemote](#bool-localitemisremote-const)() const override                                                                                                                                                                                       |

## Private Slots

| Type   | Name                                                                                                 |
| ------ | ---------------------------------------------------------------------------------------------------- |
| `void` | [mouseDoubleClickEvent](#void-localitemmousedoubleclickeventqmouseevent-slot)(QMouseEvent*) override |
| `void` | [on_button_check_clicked](#void-remoteitemon_button_check_clicked-slot)() override                   |

## Detailed Description

### Member Function Documentation

#### LocalItem::LocalItem(const int id, const [QString](https://doc.qt.io/qt-5/qstring.html) title, const [QDate](https://doc.qt.io/qt-5/qdate.html) deadline, const bool checked = false, [QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [LocalItem](#localitem) with id number `id`, task name `title`, deadline date `deadline`, completed status `checked` and parent node `parent`. `checked` has a default value `false` because it is `false` when creating new tasks.

#### LocalItem::~LocalItem()

Destroy the [LocalItem](#localitem), deleting all its children.

#### void LocalItem::mouseDoubleClickEvent([QMouseEvent](https://doc.qt.io/qt-5/qmouseevent.html)*) `[slot]`

The slot function emitted when the item is double clicked. A textbox where the users can edit and modify the name and deadline of the task will pop up. **This function is exclusive for [LocalItem](#localitem).**

#### void LocalItem::on_button_check_clicked() `[slot]`

The slot function emitted when the check button is clicked. A file will be picked with the file selector dialog and uploaded to server as homework file. Then `checked` will be set to whether the homework file is uploaded successfully.

#### ShowState LocalItem::getShowState() const

When the item is deleted return `ShowState::NONE`. Otherwise return `ShowState::LOCAL`.

**See also** [ShowState](#enum-checkitemshowstate).

#### bool LocalItem::isRemote() const

Return `false` because it is a [LocalItem](#localitem).

# RemoteItem

## Private Types

| Type      | Name                                      |
| --------- | ----------------------------------------- |
| `QString` | [directory](#qstring-remoteitemdirectory) |

## Public Functions

| Type        | Name                                                                                                                                                                                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|             | [RemoteItem](#remoteitemremoteitemconst-int-id-const-qstring-title-const-qdate-deadline-const-qstring-directory-const-bool-checked-qwidget-parent--nullptr)(const int id, const QString title, const QDate deadline, const QString directory, const bool checked, QWidget* = nullptr) |
|             | [~RemoteItem](#remoteitemremoteitem)()                                                                                                                                                                                                                                                |
| `QString`   | [getDirectory](#qstring-remoteitemgetdirectory-const)() const                                                                                                                                                                                                                         |
| `ShowState` | [getShowState](#showstate-remoteitemgetshowstate-const)() const override                                                                                                                                                                                                              |
| `bool`      | [isRemote](#bool-remoteitemisremote-const)() const override                                                                                                                                                                                                                           |
| `bool`      | [isSame](#bool-remoteitemissameqjsonvalue-target-const)(QJsonValue target) const                                                                                                                                                                                                      |

## Private Slots

| Type   | Name                                                                               |
| ------ | ---------------------------------------------------------------------------------- |
| `void` | [on_button_check_clicked](#void-remoteitemon_button_check_clicked-slot)() override |

## Detailed Description

RemoteItem is a class which implements functions for a single remote item in the homework list from the server. For example, it can upload your homework file to the server. It inherits [CheckItem](#checkitem).

### Member Type Documentation

#### [QString](https://doc.qt.io/qt-5/qstring.html) RemoteItem::directory

The identifier of the remote homework. Required when uploading homework files.

### Member Function Documentation

#### RemoteItem::RemoteItem(const int id, const [QString](https://doc.qt.io/qt-5/qstring.html) title, const [QDate](https://doc.qt.io/qt-5/qdate.html) deadline, const [QString](https://doc.qt.io/qt-5/qstring.html) directory, const bool checked, [QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [RemoteItem](#remoteitem) with id number `id`, homework name `title`, deadline date `deadline`, homework identifier `directory`, completed status `checked` and parent node `parent`.

#### RemoteItem::~RemoteItem()

Destroy the [RemoteItem](#remoteitem), deleting all its children.

#### void RemoteItem::on_button_check_clicked() `[slot]`

The slot function emitted when the check button is clicked. A file will be picked with the file selector dialog and uploaded to server as homework file. Then `checked` will be set to whether the homework file is uploaded successfully.

#### [QString](https://doc.qt.io/qt-5/qstring.html) RemoteItem::getDirectory() const

Return the value of [directory](#qstring-remoteitemdirectory).

#### ShowState RemoteItem::getShowState() const

When the item is deleted, expired or the network is offline, return `ShowState::NONE`. Otherwise return `ShowState::REMOTE`.

**See also** [ShowState](#enum-checkitemshowstate).

#### bool RemoteItem::isRemote() const

Return `true` because it is a [RemoteItem](#remoteitem).

#### bool RemoteItem::isSame([QJsonValue](https://doc.qt.io/qt-5/qjsonvalue.html) target) const

Determine whether the item has the same `title`, `deadline` and `directory` as `target`.
