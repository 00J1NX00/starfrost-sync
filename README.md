# Starfrost SMP — AutoModSync File Repository

This repository hosts the mod and asset files that the **Starfrost SMP** server distributes to players via **AutoModSync**. It exists for one purpose: to give the sync system a stable place to download files from. It is **not** a general-purpose mod download site.

## How it works

1. The Starfrost SMP server runs AutoModSync with a config that lists every file clients need.
2. 2. Each entry in the server config references a file in this repo by:
   3.    - **Jar name** (e.g. `examplemod-1.4.2.jar`)
         -    - **Version**
              -    - **Raw download URL** pointing at the file in this repo
                   -    - **SHA-1 hash** used to verify the download is intact and unmodified
                        - 3. When a player joins the server, their AutoModSync client compares its local files against the server's list, downloads anything missing or outdated from the URLs here, and verifies each file against its SHA-1 before installing it.
                         
                          4. ## Repository structure
                         
                          5. - Jars are stored at stable paths so their raw URLs don't break. **Do not rename or move files** that are referenced by a live server config — add a new file and update the config instead.
                             - - When updating a mod, upload the new jar, then update the server config with the new name, version, URL, and SHA-1.
                               - - Keep old versions until no live config references them.
                                
                                 - ## Generating a SHA-1
                                
                                 - ```
                                   # Windows (PowerShell)
                                   Get-FileHash .\examplemod-1.4.2.jar -Algorithm SHA1

                                   # Linux/macOS
                                   sha1sum examplemod-1.4.2.jar
                                   ```

                                   ## Important

                                   - Files here are intended **only** for members of the Starfrost SMP server, delivered automatically by the sync client.
                                   - - Before adding any third-party mod, check its license. See **NOTICE.md** — mods that don't permit redistribution must not be hosted here.
                                     - 
