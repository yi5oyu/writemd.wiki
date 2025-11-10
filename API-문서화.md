## Swagger
<img width="725" height="651" alt="{C5E63DEA-67C2-43A2-8A0C-F1A2AED31ADF}" src="https://github.com/user-attachments/assets/79075737-6fad-42da-bde2-f38232a11c3d" />

<img width="725" height="654" alt="{8F6777D4-DDD8-4CF9-9CC5-F8B1B40340C4}" src="https://github.com/user-attachments/assets/90ebc287-42b6-4f75-9bb3-caa0c5aadc5d" />

<img width="725" height="652" alt="{B5F91E0D-6C36-4DEC-99F8-6E3245853E50}" src="https://github.com/user-attachments/assets/479baddb-786a-47dd-8bb9-9508615fb626" />

### **chat-controller**

#### `POST` /api/chat/lmstudio

`chatCompletion`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `string`

</details>

#### `POST` /api/chat/stop/{sessionId}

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

#### `POST` /api/chat/structure/{userId}/{apiId}

`getRepoStructure`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `POST` /api/chat/direct/{userId}/{apiId}

`directChat`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `POST` /api/chat/document/{userId}/{apiId}

`analyzeDocument`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `POST` /api/chat/{userId}/{sessionId}/{apiId}

`chat`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `GET` /api/chat/connected

`checkConnection`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Response (200 OK)**
  - `Schema`: `string`

</details>

#### `GET` /api/chat/stream/{sessionId}

`streamChat`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |
- **Response (200 OK)**
  - `Content-Type`: `text/event-stream`
  - `Schema`: `SseEmitter`

</details>

#### `GET` /api/chat/sessions/{noteId}

`getSessions`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: Array of `ConversationDTO`

</details>

#### `GET` /api/chat/analysis/{userId}/{apiId}

`streamAnalysis`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
  | `apiId`  | integer | true     |
- **Response (200 OK)**
  - `Content-Type`: `text/event-stream`
  - `Schema`: `SseEmitter`

</details>

#### `POST` /api/chat/analysis/{userId}/{apiId}

`analyzeRepository`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `GET` /api/chat/{sessionId}

`getChats`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: Array of `ChatDTO`

</details>

#### `DELETE` /api/chat/{sessionId}

`deleteSession`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name      | Type    | Required |
  | :-------- | :------ | :------- |
  | `sessionId` | integer | true     |
- **Response (200 OK)**

</details>

#### `DELETE` /api/chat/sessions/user/{userId}

`deleteAllUserSessions`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
- **Response (200 OK)**

</details>

---

### **github-controller**

#### `POST` /api/github/repo/{owner}/{repo}/file

`createOrUpdateFile`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `GET` /api/github/repo/{owner}/{repo}/contents/{path}

`getFileContent`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `path`  | string | true     |
- **Response (200 OK)**
  - `Schema`: `GitContentDTO`

</details>

#### `GET` /api/github/repo/{owner}/{repo}/folder/{sha}

`getFolderContents`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `sha`   | string | true     |
- **Response (200 OK)**
  - `Schema`: Array of `GitContentDTO`

</details>

#### `GET` /api/github/repo/{owner}/{repo}/blobs/{sha}

`getBlobFile`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `owner` | string | true     |
  | `repo`  | string | true     |
  | `sha`   | string | true     |
- **Response (200 OK)**
  - `Schema`: `GitContentDTO`

</details>

#### `GET` /api/github/repo/{githubId}

`getGitInfo`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |
- **Response (200 OK)**
  - `Schema`: Array of `GitRepoDTO`

</details>

---

### **memo-controller**

#### `POST` /api/memo/{githubId}

`saveMemo`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `GET` /api/memo/{userId}

`getMemos`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: Array of `MemoDTO`

</details>

#### `DELETE` /api/memo/{memoId}

`deleteMemo`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `memoId` | integer | true     |
- **Response (200 OK)**

</details>

---

### **note-controller**

#### `POST` /api/note/create/{githubId}

`createNote`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `NoteDTO`

</details>

#### `PUT` /api/note/name/{noteId}

`updateNoteName`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `NoteDTO`

</details>

#### `GET` /api/note/{noteId}

`getNote`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: `NoteDTO`

</details>

#### `PUT` /api/note/{noteId}

`updateMarkdownText`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `Texts`

</details>

#### `POST` /api/note/{noteId}

`createSession`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `object`
- **Response (200 OK)**
  - `Schema`: `ConversationDTO`

</details>

#### `DELETE` /api/note/{noteId}

`deleteNote`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `noteId` | integer | true     |
- **Response (200 OK)**

</details>

---

### **redis-controller**

#### `POST` /redis/set

`set`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Query Parameters**
  | Name    | Type   | Required |
  | :------ | :----- | :------- |
  | `key`   | string | true     |
  | `value` | string | true     |
- **Response (200 OK)**

</details>

#### `GET` /redis/get

`get`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Query Parameters**
  | Name  | Type   | Required |
  | :---- | :----- | :------- |
  | `key` | string | true     |
- **Response (200 OK)**
  - `Schema`: `string`

</details>

#### `DELETE` /redis/del

`delete`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Query Parameters**
  | Name  | Type   | Required |
  | :---- | :----- | :------- |
  | `key` | string | true     |
- **Response (200 OK)**

</details>

---

### **template-controller**

#### `POST` /api/template/{githubId}

`createOrUpdateTemplate`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |
- **Request Body**
  - `Content-Type`: `application/json`
  - `Schema`: `FolderDTO`
- **Response (200 OK)**
  - `Schema`: `Templates`

</details>

#### `GET` /api/template/{githubId}

`getUserTemplates`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |
- **Response (200 OK)**
  - `Schema`: Array of `FolderDTO`

</details>

#### `PUT` /api/template/folder/{folderId}/{folderName}

`updateFolderTitle`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name         | Type    | Required |
  | :----------- | :------ | :------- |
  | `folderId`   | integer | true     |
  | `folderName` | string  | true     |
- **Response (200 OK)**
  - `Schema`: `Folders`

</details>

#### `DELETE` /api/template/{templateId}

`deleteTemplate`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name         | Type    | Required |
  | :----------- | :------ | :------- |
  | `templateId` | integer | true     |
- **Response (200 OK)**

</details>

#### `DELETE` /api/template/folder/{folderId}

`deleteFolder`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type    | Required |
  | :--------- | :------ | :------- |
  | `folderId` | integer | true     |
- **Response (200 OK)**

</details>

---

### **test-controller**

#### `GET` /test/claude

`testClaude`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Response (200 OK)**
  - `Schema`: `string`

</details>

#### `GET` /test/openai

`testOpenAI`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Response (200 OK)**
  - `Schema`: `string`

</details>

---

### **user-controller**

#### `POST` /api/user/key/{userId}/{githubId}

`saveAPIKey`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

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

</details>

#### `GET` /api/user/current-user

`getCurrentUser`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Response (200 OK)**
  - `Schema`: `object`

</details>

#### `GET` /api/user/info

`getUserInfo`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Response (200 OK)**
  - `Schema`: `UserDTO`

</details>

#### `GET` /api/user/key/{userId}

`getAPIKeys`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
- **Response (200 OK)**
  - `Schema`: Array of `APIDTO`

</details>

#### `DELETE` /api/user/key/{apiId}

`deleteApiKey`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name    | Type    | Required |
  | :------ | :------ | :------- |
  | `apiId` | integer | true     |
- **Response (200 OK)**

</details>

#### `DELETE` /api/user/{githubId}

`deleteUser`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name       | Type   | Required |
  | :--------- | :----- | :------- |
  | `githubId` | string | true     |
- **Response (200 OK)**

</details>

#### `DELETE` /api/user/{userId}/data

`deleteUserData`

<details>
<summary><b>📋 상세 정보 보기</b></summary>

- **Path Parameters**
  | Name     | Type    | Required |
  | :------- | :------ | :------- |
  | `userId` | integer | true     |
- **Response (200 OK)**

</details>