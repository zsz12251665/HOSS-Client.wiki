![NetworkAPI_ProgressDialog](svgs/NetworkAPI_ProgressDialog.svg)

# NetworkAPI_ProgressDialog

## Protected Types

| Type                             | Name                                  |
| -------------------------------- | ------------------------------------- |
| `Ui::NetworkAPI_ProgressDialog*` | [ui](#uinetworkapi_progressdialog-ui) |

## Public Functions

| Type | Name                                                                                                                               |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------- |
|      | [NetworkAPI_ProgressDialog](#networkapi_progressdialognetworkapi_progressdialogqwidget-parent--nullptr)(QWidget *parent = nullptr) |
|      | [~NetworkAPI_ProgressDialog](#networkapi_progressdialognetworkapi_progressdialog)()                                                |

## Public Slots

| Type   | Name                                                                                                                                                              |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `void` | [updateProgress](#void-networkapi_progressdialogupdateprogressconst-int-currentvalue-const-int-maximumvalue-slot)(const int currentValue, const int maximumValue) |

## Detailed Description

NetworkAPI_ProgressDialog is a dialog with a progress bar. It is used to show the progress of the transmission with the server.

### Member Type Documentation

#### Ui::NetworkAPI_ProgressDialog *ui

The UI pointer of the NetworkAPI_ProgressDialog, with the same structure as the tree structure of UI widgets.

### Member Function Documentation

#### NetworkAPI_ProgressDialog::NetworkAPI_ProgressDialog([QWidget](https://doc.qt.io/qt-5/qwidget.html) *parent = nullptr)

Construct a [NetworkAPI_ProgressDialog](#networkapi_progressdialog) with parent node `parent`.

#### NetworkAPI_ProgressDialog::~NetworkAPI_ProgressDialog()

Destroy the [NetworkAPI_ProgressDialog](#networkapi_progressdialog), deleting all its children.

#### void NetworkAPI_ProgressDialog::updateProgress(const int currentValue, const int maximumValue) `[slot]`

The slot function to update the progress by reassigning the maximum value and the current value.
