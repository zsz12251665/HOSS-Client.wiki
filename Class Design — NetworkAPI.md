![NetworkAPI](svgs/NetworkAPI.svg)

# NetworkAPI

## Private Types

| Type   | Name                                   |
| ------ | -------------------------------------- |
| `QUrl` | [serverURL](#qurl-networkapiserverurl) |

## Private Functions

| Type                     | Name                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `QPair<int, QJsonArray>` | [fetchRemoteToDos](#qpairint-qjsonarray-networkapifetchremotetodosqhttpmultipart-form)(QHttpMultiPart* form) |
| `int`                    | [uploadHomework](#int-networkapiuploadhomeworkqhttpmultipart-form)(QHttpMultiPart* form)                     |

## Public Functions

| Type | Name                                  |
| ---- | ------------------------------------- |
|      | [NetworkAPI](#)(const QUrl serverURL) |
|      | [~NetworkAPI](#)()                    |

## Static Private Constants

| Type      | Name               |
| --------- | ------------------ |
| `QString` | [FORM_BOUNDARY](#) |

## Static Public Functions

| Type                     | Name                                                                                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `QPair<int, QJsonArray>` | [fetchRemoteToDos](#qpairint-qjsonarray-networkapifetchremotetodosconst-settings-settings-static)(const Settings &settings)                              |
| `int`                    | [uploadHomework](#int-networkapiuploadhomeworkconst-settings-settings-const-qstring-directory-static)(const Settings &settings, const QString directory) |
| `bool`                   | [isOnline](#bool-networkapiisonline-static)()                                                                                                            |

## Detailed Description

NetworkAPI is a class which implements the functions contacting with the server for remote tasks such as uploading remote homework files and fetching remote homework list from the server.

### Member Type Documentation

#### [QString](https://doc.qt.io/qt-5/qstring.html) NetworkAPI::FORM_BOUNDARY `[static]`

A string used to mark the boundary of the form components. Generated when the program launches.

#### [QUrl](https://doc.qt.io/qt-5/qurl.html) NetworkAPI::serverURL

URL of the server. Used when fetching remote homework list and uploading remote homework files.

### Member Function Documentation

#### NetworkAPI::NetworkAPI(const [QUrl](https://doc.qt.io/qt-5/qurl.html) serverURL)

Construct a [NetworkAPI](#networkapi) with the URL of the server `serverURL`.

#### NetworkAPI::~NetworkAPI()

Destroy the [NetworkAPI](#networkapi), deleting all its members.

#### [QPair](https://doc.qt.io/qt-5/qpair.html)<int, [QJsonArray](https://doc.qt.io/qt-5/qjsonarray.html)> NetworkAPI::fetchRemoteToDos([QHttpMultiPart](https://doc.qt.io/qt-5/qhttpmultipart.html)* form)

Send a request to fetch the remote homework list from `serverURL` with the information in `form`. Return the HTTP Status Code and the list fetched after the request is finished.

#### int NetworkAPI::uploadHomework([QHttpMultiPart](https://doc.qt.io/qt-5/qhttpmultipart.html)* form)

Send a request to upload the homework file to `serverURL` with the information and file in `form`. Return the HTTP Status Code after the request is finished.

<!-- Settings link -->
#### [QPair](https://doc.qt.io/qt-5/qpair.html)<int, [QJsonArray](https://doc.qt.io/qt-5/qjsonarray.html)> NetworkAPI::fetchRemoteToDos(const [Settings]() &settings) `[static]`

Fetch the remote homework with the information in `settings`. Return the HTTP Status Code and the list fetched after the request is finished.

<!-- Settings link -->
#### int NetworkAPI::uploadHomework(const [Settings]() &settings, const [QString](https://doc.qt.io/qt-5/qstring.html) directory) `[static]`

Pop a dialog for the user to choose a file as the homework of `directory` and upload it to the server with the information provided in `settings`. Return the HTTP Status Code after the request is finished.

#### bool NetworkAPI::isOnline() `[static]`

Determine whether the computer has connected to network.

**Attention**: The function cannot tell whether Internet is accessible. Connecting to LAN will also lead to a `true`. So even if "is online", the server might be unreachable.
