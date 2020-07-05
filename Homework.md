![Homework](svgs/Homework.svg)

# Homework

## Protected Types

| Type            | Name                 |
| --------------- | -------------------- |
| `Ui::Homework*` | [ui](#uihomework-ui) |

## Private Types

| Type        | Name                                                           |
| ----------- | -------------------------------------------------------------- |
| `enum`      | [ShowState](#enum-homeworkshowstate){NONE, LOCAL, REMOTE, ALL} |
| `Storage`   | [list](#storage-homeworklist)                                  |
| `ShowState` | [currentState](#showstate-homeworkcurrentstate)                |

## Private Functions

| Type   | Name                                                                                       |
| ------ | ------------------------------------------------------------------------------------------ |
| `void` | [addItem](#void-homeworkadditemcheckitem-item)(CheckItem *item)                            |
| `void` | [showItems](#void-homeworkshowitemsconst-showstate-currentstate)(const ShowState newState) |

## Public Functions

| Type | Name                                                                            |
| ---- | ------------------------------------------------------------------------------- |
|      | [Homework](#homeworkhomeworkqwidget-parent--nullptr)(QWidget *parent = nullptr) |
|      | [~Homework](#homeworkhomework)()                                                |

## Private Slots

| Type   | Name                                                                            |
| ------ | ------------------------------------------------------------------------------- |
| `void` | [changeEvent](#void-homeworkchangeeventqevent-e-slot)(QEvent *e) override       |
| `void` | [on_button_add_clicked](#void-homeworkon_button_add_clicked-slot)()             |
| `void` | [on_button_help_clicked](#void-homeworkon_button_help_clicked-slot)()           |
| `void` | [on_button_new_clicked](#void-homeworkon_button_new_clicked-slot)()             |
| `void` | [on_button_settings_clicked](#void-homeworkon_button_settings_clicked-slot)()   |
| `void` | [on_button_update_clicked](#void-homeworkon_button_update_clicked-slot)()       |
| `void` | [on_edit_title_returnPressed](#void-homeworkon_edit_title_returnpressed-slot)() |
| `void` | [on_radio_all_clicked](#void-homeworkon_radio_all_clicked-slot)()               |
| `void` | [on_radio_local_clicked](#void-homeworkon_radio_local_clicked-slot)()           |
| `void` | [on_radio_remote_clicked](#void-homeworkon_radio_remote_clicked-slot)()         |

## Detailed Description

Homework is the main window class of the program. It implements functions of the main interface such as adding or deleting an item, refreshing the remote homework lists and opening help manual.

### Member Type Documentation

#### Ui::Homework *ui

The UI pointer of the Homework, with the same structure as the tree structure of UI widgets.

#### enum Homework::ShowState

The show state is the selector of which items can be shown. The following state values are possible:

| Constant                    | Value | Description                      |
| --------------------------- | ----- | -------------------------------- |
| Homework::ShowState::NONE   | 0     | No items will be shown.          |
| Homework::ShowState::LOCAL  | 1     | Only local items will be shown.  |
| Homework::ShowState::REMOTE | 2     | Only remote items will be shown. |
| Homework::ShowState::ALL    | 3     | All items will be shown.         |

#### [[Storage]] Homework::list

The item list at local. Used to storage items in a local file.

#### [ShowState](#enum-homeworkshowstate) Homework::currentState

The current ShowState of the items. Used when new items are added.

**See also** [addItem](#void-homeworkadditemcheckitem-item)(CheckItem *item).

### Member Function Documentation

#### Homework::Homework([QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [Homework](#homework) with parent node `parent` and initialize settings, UI, local list and remote list.

#### Homework::~Homework()

Destroy the [Homework](#homework), deleting all its children.

#### void Homework::addItem([[CheckItem]]* item)

Add the item to [list](#storage-homeworklist) and initialize UI for it (add it into the layout and show it according to [currentState](#showstate-homeworkcurrentstate)).

#### void Homework::showItems(const [ShowState](#enum-homeworkshowstate) newState)

Switch the current show state to `newState` and refresh the visibility of all items.

#### void Homework::changeEvent([QEvent](https://doc.qt.io/qt-5/qevent.html) *e) `[slot]`

The slot function emitted when the translation is changed. The text in the UI will be retranslated.

#### void Homework::on_button_add_clicked() `[slot]`

The slot function emitted when the add button at the bottom is clicked. A new local item will be created according to what users have input in the textbox and the date selector. (No action when the textbox is empty)

#### void Homework::on_button_help_clicked() `[slot]`

The slot function emitted when the help button at the top is clicked. A manual document will be opened.

#### void Homework::on_button_new_clicked() `[slot]`

The slot function emitted when the new button at the top is clicked. A dialog will pop up so that the user can fill in the name and the deadline of the new task.

#### void Homework::on_button_settings_clicked() `[slot]`

The slot function emitted when the settings button at the top is clicked. A dialog will pop up so that the user can edit the settings (server URL, student name, student number and background). When new settings is applied, the remote homework list will be updated.

#### void Homework::on_button_update_clicked() `[slot]`

The slot function emitted when the update button at the top is clicked. The remote homework list will be updated. It's a manual update trigger so that the user can update to the latest remote homework list without restarting the program.

#### void Homework::on_edit_title_returnPressed() `[slot]`

The slot function emitted when the user presses enter in the textbox at the bottom. A new local item will be created according to what users have input in the textbox and the date selector. (No action when the textbox is empty)

The action is the same as [on_button_add_clicked](#void-homeworkon_button_add_clicked-slot)().

#### void Homework::on_radio_all_clicked() `[slot]`

The slot function emitted when the radio button with label "All" is clicked. All tasks will be listed in the main interface. (When the network is offline, only local tasks will be listed)

#### void Homework::on_radio_local_clicked() `[slot]`

The slot function emitted when the radio button with label "Local" is clicked. Only local tasks will be listed in the main interface.

#### void Homework::on_radio_remote_clicked() `[slot]`

The slot function emitted when the radio button with label "Remote" is clicked. Only remote homeworks will be listed in the main interface. (When the network is offline, no item will be listed)
