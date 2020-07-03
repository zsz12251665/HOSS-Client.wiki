![CheckItem_EditDialog](svgs/CheckItem_EditDialog.svg)

# CheckItem_EditDialog

## Protected Types

| Type                        | Name                             |
| --------------------------- | -------------------------------- |
| `Ui::CheckItem_EditDialog*` | [ui](#uicheckitem_editdialog-ui) |

## Public Functions

| Type      | Name                                                                                                                                                                                                                                                                  |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|           | [CheckItem_EditDialog](#checkitem_editdialogcheckitem_editdialogconst-qstring-title--qstring-const-qdate-deadline--qdatecurrentdate-qwidget-parent--nullptr)(const QString title = QString(), const QDate deadline = QDate::currentDate(), QWidget *parent = nullptr) |
|           | [~CheckItem_EditDialog](#checkitem_editdialogcheckitem_editdialog)()                                                                                                                                                                                                  |
| `QString` | [getTitle](#qstring-checkitem_editdialoggettitle-const)() const                                                                                                                                                                                                       |
| `QDate`   | [getDeadline](#qdate-checkitem_editdialoggetdeadline-const)() const                                                                                                                                                                                                   |

## Detailed Description

CheckItem_EditDialog is a dialog where you can edit the name and the deadline of the task. It mainly implements the functions in the edit dialog.

### Member Type Documentation

#### Ui::CheckItem_EditDialog *ui

The UI pointer of the CheckItem_EditDialog, with the same structure as the tree structure of UI widgets.

### Member Function Documentation

#### CheckItem_EditDialog::CheckItem_EditDialog(const [QString](https://doc.qt.io/qt-5/qstring.html) title = [QString](https://doc.qt.io/qt-5/qstring.html#QString)(), const [QDate](https://doc.qt.io/qt-5/qdate.html) deadline = [QDate::currentDate](https://doc.qt.io/qt-5/qdate.html#currentDate)(), [QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [CheckItem_EditDialog](#checkitem_editdialog) with task name `title`, deadline date `deadline` and parent node `parent` and initialize UI (especially the value labels).

#### CheckItem_EditDialog::~CheckItem_EditDialog()

Destroy the [CheckItem_EditDialog](#checkitem_editdialog), deleting all its children.

#### [QString](https://doc.qt.io/qt-5/qstring.html) CheckItem_EditDialog::getTitle() const

Return the value of the title that the user has inputted.

#### [QDate](https://doc.qt.io/qt-5/qdate.html) CheckItem_EditDialog::getDeadline() const

Return the value of the deadline that the user has inputted.
