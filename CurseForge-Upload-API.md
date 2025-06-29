The base url of the CurseForge Upload API is:  
https://minecraft.curseforge.com

---

# Generate a token

To access the API, you must first generate an API token.  
You can do this by visiting the following page:  
[API Tokens](https://authors-old.curseforge.com/account/api-tokens).

---

# Authentication

_To be documented._

---

# Project Upload API

To upload a file, send a POST request to:  
`/api/projects/{projectId}/upload-file`

The request must be of type `multipart/form-data` and include two fields:  
- `metadata`: A JSON string containing metadata about the file (Specified below).
- `file`: The actual file to upload.

## Sepcification

- `projectId`:  
The ID of your project. Found in the URL when you go to its overview page.
- `metadata`: 
```
{
  "changelog": "A string describing changes.",
  "changelogType": "markdown", // Optional: "text", "html", or "markdown". Defaults to "text".
  "displayName": "Nemo's Mod Title", // Optional:  Friendly name shown on CurseForge. Defaults to file name if not set.
  "parentFileID": 42, // Optional: ID of the file this one is based on. If set, gameVersions must not be provided.
  "gameVersions": [157, 158], // Required unless parentFileID is set. Use IDs from the Game Versions API.
  "releaseType": "release", // One of "alpha", "beta", or "release".
  "isMarkedForManualRelease": false, // Optional: If true, file must be manually released after approval.
  "relations": {
    "projects": [
      {
        "slug": "nemos-mod", // Slug of related project (from its CurseForge URL).
        "type": "requiredDependency" // Choose one: "embeddedLibrary", "incompatible", "optionalDependency", "requiredDependency", "tool"
      }
    ]
  }
}
```
- `file`:  
The actual file to upload (e.g., the JAR file of your Minecraft mod).
