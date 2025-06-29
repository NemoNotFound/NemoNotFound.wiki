The CurseForge API allows users to automate the management of their projects and retrieve data such as game versions, dependencies, and more from CurseForge.

> Note: All URIs are relative to the site the project is hosted on (e.g., https://minecraft.curseforge.com), unless stated otherwise.

---
<br>

# Generate a token

To use the CurseForge Upload API, you first need to generate an API token.

1. Visit the [API Tokens page](https://authors-old.curseforge.com/account/api-tokens).
2. Give the token a recognizable name and generate it.
3. Copy the token and store it securely - you'll need it for authentication in your API requests.

> ⚠️ **Keep your token private.** If exposed, revoke and regenerate it immediately.

---
<br>

# Authentication

To authenticate with the API, you must include your generated token in one of the following ways:  

### Option 1: HTTP Header
Include the token as a header in your request:
`X-Api-Token: your_token_here`

### Option 2: Query Parameter
Alternatively, append the token as a query parameter:
`?token=your_token_here`

> ⚠️ **Note:** Use HTTPS to ensure your token is transmitted securely.

---
<br>

# Project Upload File API

To upload a file, send a POST request to:  
`/api/projects/{projectId}/upload-file`

The request must be of type `multipart/form-data` and include two fields:  
- `metadata`: A JSON string containing metadata about the file.
- `file`: The actual file to upload.

## Sepcification

### `projectId`
The ID of your project. Found in the URL when you go to its overview page.

### `metadata`
The request payload containing metadata about the file.

```json
{
  "changelog": "A string describing changes.",
  "changelogType": "markdown",
  "displayName": "Nemo's Mod Title",
  "parentFileID": 42,
  "gameVersions": [157, 158], 
  "releaseType": "release",
  "isMarkedForManualRelease": false,
  "relations": {
    "projects": [
      {
        "slug": "nemos-mod",
        "projectID": "74924",
        "type": "requiredDependency"
      }
    ]
  }
}
```

#### `changelogType`
- Otional.
- One of `"text"`, `"html"`, or `"markdown"`.
- Defaults to `"text"`.

#### `displayName`
- Optional.
- A friendly name shown on CurseForge.
- If omitted, the file name will be displayed.

#### `parentFileID`
- Optional.
- The ID of the parent file.
- If set, gameVersions must not be provided.

#### `gameVersions`
- Leave empty if `parentFileID` is set.
- Use version IDs retrieved from the [Game Versions API](#game-versions-api).
- If your file targets a specific mod loader (e.g., Fabric), you **must also** include the mod loader's version ID.

#### `releaseType`
- One of `"alpha"`, `"beta"`, or `"release"`.

#### `isMarkedForManualRelease`
- Optional.
- If `true`, file must be manually released after approval.
- Defaults to `false`.

#### `slug`
- The slug of a related project, as found in its CurseForge URL.

#### `projectID`
- Optional.
- Used to get an exact project match

#### `type`
- One of: `"embeddedLibrary"`, `"incompatible"`, `"optionalDependency"`, `"requiredDependency"`, `"tool"`

### `file` 
The actual file to upload (e.g., the JAR file of your Minecraft mod).

---
<br>

# Project File Management API

_To be documented._

---
<br>

# Game Versions API
The **Game Version API** allows you to retrieve version IDs for game versions, mod loaders, Java versions and server-side environments.
To get the list of available versions, issue a `GET` request to:  
`/api/game/versions`.  

It returns an array of JSON objects, each representing a game version.

## Specifiaction

### `Version`
Each `version` object looks like this:

```json
{
  "id": 158,
  "gameVersionTypeID": 42, 
  "name": "1.8.4",
  "slug": "1-8-4"
}
```

#### `id`
The ID to specify in the file upload/management API under `gameVersions`.  

#### `gameVersionTypeID`
Each minor version has its own `gameVersionTypeID`.  
For example: All Minecraft **1.21.\*** versions share the `gameVersionTypeID` **77784**.  

This may differ for other games, as I couldn't test those.

> Mod loaders are handled separately — for example, mod loaders for Minecraft use the `gameVersionTypeID` **68441**.  

> **Hint:**  
> To get Minecraft's `gameVersionTypeIDs`, check out CurseForge's [Get Minecraft Versions API](https://docs.curseforge.com/rest-api/#get-minecraft-versions).  
> To get the `gameVersionTypeIDs` for other games, use the [Get Version Types API](https://docs.curseforge.com/rest-api/#get-version-types).


## Most used Version IDs

### Mod Loader Version IDs

- **Fabric:** `7499`  
- **Forge:** `7498`  
- **NeoForge:** `10150`  
- **Quilt:** `9153`
- **Rift:** `7500`
- **Risugami's ModLoader:** `9967`
- **Flint Loader:** `10677`

### Server-Side Environment IDs
- **Client:** `9638`
- **Server:** `9639`

### Java Version IDs
- **Java 6:** `4456`
- **Java 7:** `4457`
- **Java 8:** `4458`
- **Java 9:** `6762`
- **Java 10:** `7113`
- **Java 11:** `8320`
- **Java 12:** `8321`
- **Java 13:** `8322`
- **Java 14:** `8323`
- **Java 15:** `8324`
- **Java 16:** `8325`
- **Java 17:** `8326`
- **Java 18:** `8634`
- **Java 19:** `11133`
- **Java 20:** `11134`
- **Java 21:** `11135`
- **Java 22:** `11136`