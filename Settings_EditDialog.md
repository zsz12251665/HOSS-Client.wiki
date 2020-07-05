![Settings_EditDialog](svgs/Settings_EditDialog.svg)

# Settings_EditDialog

## Protected Types

| Type                       | Name                            |
| -------------------------- | ------------------------------- |
| `Ui::Settings_EditDialog*` | [ui](#uisettings_editdialog-ui) |

## Public Functions

| Type      | Name                                                                                                                                                                                                                                                                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|           | [Settings_EditDialog](#settings_editdialogsettings_editdialogconst-qstring-server-const-qstring-name-const-qstring-number-const-qstring-background-const-qstring-language-qwidget-parent--nullptr)(const QString server, const QString name, const QString number, const QString background, const QString language, QWidget *parent = nullptr) |
|           | [~Settings_EditDialog](#settings_editdialogsettings_editdialog)()                                                                                                                                                                                                                                                                               |
| `QString` | [getServer](#qstring-settings_editdialoggetserver-const)() const                                                                                                                                                                                                                                                                                |
| `QString` | [getName](#qstring-settings_editdialoggetname-const)() const                                                                                                                                                                                                                                                                                    |
| `QString` | [getNumber](#qstring-settings_editdialoggetnumber-const)() const                                                                                                                                                                                                                                                                                |
| `QString` | [getBackground](#qstring-settings_editdialoggetbackground-const)() const                                                                                                                                                                                                                                                                        |
| `QString` | [getLanguage](#qstring-settings_editdialoggetlanguage-const)() const                                                                                                                                                                                                                                                                            |


## Private Slots

| Type   | Name                                                                                         |
| ------ | -------------------------------------------------------------------------------------------- |
| `void` | [on_button_background_clicked](#void-settings_editdialogon_button_background_clicked-slot)() |

## Detailed Description

Settings_EditDialog is a dialog where you can edit the URL of remote server, student name, student number, background preference and preferred language. It mainly implements the functions in the edit dialog.

### Member Type Documentation

#### Ui::Settings_EditDialog *ui

The UI pointer of the Settings_EditDialog, with the same structure as the tree structure of UI widgets.

### Member Function Documentation

#### Settings_EditDialog::Settings_EditDialog(const [QString](https://doc.qt.io/qt-5/qstring.html) server, const [QString](https://doc.qt.io/qt-5/qstring.html) name, const [QString](https://doc.qt.io/qt-5/qstring.html) number, const [QString](https://doc.qt.io/qt-5/qstring.html) background, const [QString](https://doc.qt.io/qt-5/qstring.html) language, [QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [Settings_EditDialog](#settings_editdialog) with the URL of remote server `server`, student name `name`, student number `number`, background preference `background`, preferred language `language` and parent node `parent` and initialize UI (especially the value labels).

#### Settings_EditDialog::~Settings_EditDialog()

Destroy the [Settings_EditDialog](#settings_editdialog), deleting all its children.

#### void Settings_EditDialog::on_button_background_clicked() `[slot]`

The slot function emitted when the background button is clicked. The user can choose a picture as the background of the main interface of the application.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings_EditDialog::getServer() const

Return the value of the URL of remote server.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings_EditDialog::getName() const

Return the value of the student name.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings_EditDialog::getNumber() const

Return the value of the student number.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings_EditDialog::getBackground() const

Return the value of the background preference.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings_EditDialog::getLanguage() const

Return the value of the preferred language.

**Attention**: Only English (`ENG`) and Chinese Simplified (`CHS`) is supported now.
