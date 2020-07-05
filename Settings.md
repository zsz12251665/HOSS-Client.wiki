![Settings](svgs/Settings.svg)

# Settings

## Public Functions

| Type      | Name                                                                                                     |
| --------- | -------------------------------------------------------------------------------------------------------- |
|           | [Settings](#settingssettingsconst-qstring-filename--%22settings%22)(const QString filename = "settings") |
|           | [~Settings](#settingssettings)()                                                                         |
| `QString` | [getServer](#qstring-settingsgetserver-const)() const                                                    |
| `QString` | [getName](#qstring-settingsgetname-const)() const                                                        |
| `QString` | [getNumber](#qstring-settingsgetnumber-const)() const                                                    |
| `QString` | [getBackground](#qstring-settingsgetbackground-const)() const                                            |
| `QString` | [getLanguage](#qstring-settingsgetlanguage-const)() const                                                |
| `bool`    | [popEditDialog](#bool-settingspopeditdialog)()                                                           |

## Detailed Description

Settings is a class used to store the user settings like the URL of remote server, student name, student number, background preference and preferred language.

### Member Function Documentation

#### Settings::Settings(const [QString](https://doc.qt.io/qt-5/qstring.html) filename = "settings")

Construct a [Settings](#settings) with file name of the local settings `filename`.

#### Settings::~Settings()

Destroy the [Settings](#settings), deleting all its members.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings::getServer() const

Return the value of the URL of the remote server in the settings.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings::getName() const

Return the value of the student name in the settings.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings::getNumber() const

Return the value of the student number in the settings.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings::getBackground() const

Return the value of the background preference in the settings.

#### [QString](https://doc.qt.io/qt-5/qstring.html) Settings::getLanguage() const

Return the value of the preferred language in the settings.

**Attention**: Only English (`ENG`) and Chinese Simplified (`CHS`) is supported now.

#### bool Settings::popEditDialog()

A dialog where the user can edit the settings will pop up. New settings will override the old settings in the local file. Return whether the new settings is applied or not.
