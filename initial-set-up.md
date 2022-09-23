# downloading a build
builds can be found on the [releases page](https://github.com/minetest-world/mtlauncher/releases) - feel free to download the latest build for your operating system and run it!

builds are automagically generated when a commit is pushed to the **release** branch. please expect delays of ~30 minutes between the release being made and the files being available.

# building from source
- follow any instructions for your OS here: https://tauri.app/v1/guides/getting-started/prerequisites/
- install nodejs `16.14` or higher
- **linux only** install the following: `libgtk-3-dev webkit2gtk-4.0 libappindicator3-dev librsvg2-dev patchelf`
- clone the repository
- run `npm run build`

# developing locally
follow the "building from source" instructions, but run `npm run dev` instead.

the development build is hot-reloaded and runs fully locally, but using the same filesystem paths as production. do keep this in mind when tinkering with things!