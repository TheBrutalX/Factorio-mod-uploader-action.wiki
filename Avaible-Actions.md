# Action: validate

The `Validate Mod` step ensures that the `info.json` file in your mod directory is correctly formatted and contains valid information. It performs the following checks:

-   Verifies the presence of `info.json`.
-   Ensures `info.json` contains `name` and `version` fields.
-   Validates the length and format of the mod name.
-   Checks if the mod version follows semantic versioning.
-   Confirms that the mod version is newer than the version available on the Factorio Mod Portal.

If all checks pass, it exports the mod name, version, and folder as environment variables for subsequent steps.

**Input Parameters**
| Name | Description | Required | From Enviroment | Default |
|------------|------------------------------|----------|----------|------------------------|
| `MOD-FOLDER` | Path to the mod folder (specify if not root of project) | false | false | `GITHUB_WORKSPACE` |

**Output Variables**
| Name | Description |
|-------------|------------------------------|
| `MOD_NAME` | The name of the mod |
| `MOD_VERSION` | The version of the mod |
| `MOD_FOLDER` | The path to the mod folder |

# Action: compress

The `Create zip` step packages your mod directory into a zip file. This is useful for preparing the mod for upload to the Factorio Mod Portal. It performs the following actions:

-   Reads the mod name, version, and folder from environment variables.
-   Creates a temporary directory for the zip file.
-   Copies the mod directory to the temporary directory.
-   Compresses the mod directory into a zip file.
-   Exports the path to the created zip file as an environment variable.

**Input Parameters** > _If parameter not set from user the value was set from Enviroment_
| Name | Description | Required | From Enviroment | Default |
|------------|------------------------------|----------|----------|------------------------|
| `MOD-NAME` | The name of the mod | false | true | |
| `MOD-FOLDER` | Path to the mod folder | false | true | |
| `MOD-VERSION`| The version of the mod | false | true | |

**Output Variables**
| Name | Description |
|-------------|------------------------------|
| `ZIP_FILE` | The path to the created zip file |

# Action: upload

The `Upload Mod` step uploads the created zip file to the Factorio Mod Portal. It performs the following actions:

-   Reads the mod name and zip file path from environment variables.
-   Retrieves an upload URL from the Factorio Mod Portal.
-   Uploads the zip file to the retrieved URL.
-   Confirms the successful upload of the mod.

**Input Parameters** > _If parameter not set from user the value was set from Environment_
| Name | Description | Required | From Environment | Default |
|------------------|------------------------------|----------|------------------|------------------------|
| `MOD-NAME` | The name of the mod | false | true | |
| `ZIP-FILE` | The path to the zip file | false | true | |
| `FACTORIO-API-KEY` | The API key for Factorio | true | false | |
| `DOTIGNORE-FILE` | File to ignore specific file during compress | false | false | .factorioignore |

**Output Variables**
| Name | Description |
|-------------|------------------------------|
| `UPLOAD_URL`| The URL used for uploading the mod |
