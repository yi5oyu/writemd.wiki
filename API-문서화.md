## Swagger
<img width="725" height="651" alt="{C5E63DEA-67C2-43A2-8A0C-F1A2AED31ADF}" src="https://github.com/user-attachments/assets/79075737-6fad-42da-bde2-f38232a11c3d" />

<img width="725" height="654" alt="{8F6777D4-DDD8-4CF9-9CC5-F8B1B40340C4}" src="https://github.com/user-attachments/assets/90ebc287-42b6-4f75-9bb3-caa0c5aadc5d" />

<img width="725" height="652" alt="{B5F91E0D-6C36-4DEC-99F8-6E3245853E50}" src="https://github.com/user-attachments/assets/479baddb-786a-47dd-8bb9-9508615fb626" />


## **chat-controller**

### `POST` /api/chat/lmstudio
> chatCompletion

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `string`

### `POST` /api/chat/stop/{sessionId}
> stopChatStream

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: `string`

### `POST` /api/chat/structure/{userId}/{apiId}
> getRepoStructure

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `object`

### `POST` /api/chat/direct/{userId}/{apiId}
> directChat

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `string`

### `POST` /api/chat/document/{userId}/{apiId}
> analyzeDocument

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `object`

### `POST` /api/chat/{userId}/{sessionId}/{apiId}
> chat

- **Path Parameters**
  | Name        | Type    | Required |
  | :---------- | :------ | :------- |
  | `userId`    | integer | true     |
  | `sessionId` | integer | true     |
  | `apiId`     | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `string`

### `GET` /api/chat/connected
> checkConnection

- **Response (200 OK)**
  - `Schema`: `string`

### `GET` /api/chat/stream/{sessionId}
> streamChat

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |

- **Response (200 OK)**
  - `Content-Type`: `text/event-stream`
  - `Schema`: `SseEmitter`

### `GET` /api/chat/sessions/{noteId}
> getSessions

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: Array of `ConversationDTO`

### `GET` /api/chat/analysis/{userId}/{apiId}
> streamAnalysis

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |

- **Response (200 OK)**
  - `Content-Type`: `text/event-stream`
  - `Schema`: `SseEmitter`

### `POST` /api/chat/analysis/{userId}/{apiId}
> analyzeRepository

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `object`

### `GET` /api/chat/{sessionId}
> getChats

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: Array of `ChatDTO`

### `DELETE` /api/chat/{sessionId}
> deleteSession

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |

- **Response (200 OK)**

### `DELETE` /api/chat/sessions/user/{userId}
> deleteAllUserSessions

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |

- **Response (200 OK)**

---

## **github-controller**

### `POST` /api/github/repo/{owner}/{repo}/file
> createOrUpdateFile

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |

- **Query Parameters**
  | Name      | Type   | Required |
  | :-------- | :----- | :------- |
  | `path`    | string | true     |
  | `message` | string | true     |
  | `sha`     | string | false    |
  | `newPath` | string | false    |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `string`

- **Response (200 OK)**
  - `Schema`: `object`

### `GET` /api/github/repo/{owner}/{repo}/contents/{path}
> getFileContent

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `path`  | string | true     |

- **Response (200 OK)**
  - `Schema`: `GitContentDTO`

### `GET` /api/github/repo/{owner}/{repo}/folder/{sha}
> getFolderContents

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `sha`   | string | true     |

- **Response (200 OK)**
  - `Schema`: Array of `GitContentDTO`

### `GET` /api/github/repo/{owner}/{repo}/blobs/{sha}
> getBlobFile

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `sha`   | string | true     |

- **Response (200 OK)**
  - `Schema`: `GitContentDTO`

### `GET` /api/github/repo/{githubId}
> getGitInfo

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Response (200 OK)**
  - `Schema`: Array of `GitRepoDTO`

---

## **memo-controller**

### `POST` /api/memo/{githubId}
> saveMemo

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Query Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `memoId` | integer | false    |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `Memos`

### `GET` /api/memo/{userId}
> getMemos

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: Array of `MemoDTO`

### `DELETE` /api/memo/{memoId}
> deleteMemo

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `memoId` | integer | true     |

- **Response (200 OK)**

---

## **note-controller**

### `POST` /api/note/create/{githubId}
> createNote

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `NoteDTO`

### `PUT` /api/note/name/{noteId}
> updateNoteName

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `NoteDTO`

### `GET` /api/note/{noteId}
> getNote

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: `NoteDTO`

### `PUT` /api/note/{noteId}
> updateMarkdownText

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `Texts`

### `POST` /api/note/{noteId}
> createSession

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`

- **Response (200 OK)**
  - `Schema`: `ConversationDTO`

### `DELETE` /api/note/{noteId}
> deleteNote

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |

- **Response (200 OK)**

---

## **redis-controller**

### `POST` /redis/set
> set

- **Query Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `key`   | string | true     |
  | `value` | string | true     |

- **Response (200 OK)**

### `GET` /redis/get
> get

- **Query Parameters**
  | Name  | Type   | Required |
  | :---- | :----- | :------- |
  | `key` | string | true     |

- **Response (200 OK)**
  - `Schema`: `string`

### `DELETE` /redis/del
> delete

- **Query Parameters**
  | Name  | Type   | Required |
  | :---- | :----- | :------- |
  | `key` | string | true     |

- **Response (200 OK)**

---

## **template-controller**

### `POST` /api/template/{githubId}
> createOrUpdateTemplate

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `FolderDTO`

- **Response (200 OK)**
  - `Schema`: `Templates`

### `GET` /api/template/{githubId}
> getUserTemplates

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Response (200 OK)**
  - `Schema`: Array of `FolderDTO`

### `PUT` /api/template/folder/{folderId}/{folderName}
> updateFolderTitle

- **Path Parameters**
  | Name         | Type    | Required |
  | :----------- | :------ | :------- |
  | `folderId`   | integer | true     |
  | `folderName` | string  | true     |

- **Response (200 OK)**
  - `Schema`: `Folders`

### `DELETE` /api/template/{templateId}
> deleteTemplate

- **Path Parameters**
  | Name         | Type    | Required |
  | :----------- | :------ | :------- |
  | `templateId` | integer | true     |

- **Response (200 OK)**

### `DELETE` /api/template/folder/{folderId}
> deleteFolder

- **Path Parameters**
  | Name       | Type    | Required |
  | :--------- | :------ | :------- |
  | `folderId` | integer | true     |

- **Response (200 OK)**

---

## **test-controller**

### `GET` /test/claude
> testClaude

- **Response (200 OK)**
  - `Schema`: `string`

### `GET` /test/openai
> testOpenAI

- **Response (200 OK)**
  - `Schema`: `string`

---

## **user-controller**

### `POST` /api/user/key/{userId}/{githubId}
> saveAPIKey

- **Path Parameters**
  | Name       | Type    | Required |
  | :--------- | :------ | :------- |
  | `userId`   | integer | true     |
  | `githubId` | string  | true     |

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `APIDTO`

- **Response (200 OK)**
  - `Schema`: `object`

### `GET` /api/user/current-user
> getCurrentUser

- **Response (200 OK)**
  - `Schema`: `object`

### `GET` /api/user/info
> getUserInfo

- **Response (200 OK)**
  - `Schema`: `UserDTO`

### `GET` /api/user/key/{userId}
> getAPIKeys

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |

- **Response (200 OK)**
  - `Schema`: Array of `APIDTO`

### `DELETE` /api/user/key/{apiId}
> deleteApiKey

- **Path Parameters**
  | Name    | Type    | Required |
  | :------ | :------ | :------- |
  | `apiId` | integer | true     |

- **Response (200 OK)**

### `DELETE` /api/user/{githubId}
> deleteUser

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |

- **Response (200 OK)**

### `DELETE` /api/user/{userId}/data
> deleteUserData

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |

- **Response (200 OK)**


## **chat-controller**

### `POST` /api/chat/lmstudio

`chatCompletion`

<details>
<summary><b>📋 상세 정보 보기</b></summary>
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `string`
</details>

### `POST` /api/chat/stop/{sessionId}

`stopChatStream`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: `string`

</details>