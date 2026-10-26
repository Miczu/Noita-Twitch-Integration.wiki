To start local modding, first install the mod and confirm it is working.

<img width="97" height="25" alt="image" src="https://github.com/user-attachments/assets/7040dc15-9a8d-4011-a59b-d4778d0d05f5" />

Next edit your config.json and change
``"noselfupdate": false``
into ``"noselfupdate": true``

This will prevent auto update from overriding your files.

Now change existing files and/or add new files. New outcomes added to ``twitch-integration\twitch_fragments\outcomes`` should appear automatically in UI when starting the mod with "start_twitch.bat". 

<img width="128" height="23" alt="image" src="https://github.com/user-attachments/assets/ec6b3274-805a-4c06-bc59-1c2894c7e9c7" />

Now is good time to run Noita and confirm the game loads the lua code correctly, executes the added/modified outcome and the result is as expected.

If change failed, you don't need to restart the mod to edit existing files, just start new game in noita TI and outcome .lua files will be delivered again.  Unless obvious changes don't show up, then try restarting mod and noita, but this shouldn't be necessary.

When everything works as expected, create new PR on github. This will require you creating your own fork of Noita-Twitch-Integration and corresponding branch. Sometimes it is ok to work directly on your own master branch.

<img width="108" height="28" alt="image" src="https://github.com/user-attachments/assets/d5209062-a8e4-4c27-83f5-65521b473dc3" />

After uploading modified files, you need to update the manifest.json with sha256 of your added/modified files. New files require adding the paths, editing needs only changing the sha256.
It is common for github to slightly change your file, so it is safest to download your uploaded files from your github branch and generate sha256 from it. Simple site to get sha256 is https://www.strerr.com/en/sha256_file.html it works and is simple when number of files changed is reasonable.
<img width="719" height="424" alt="image" src="https://github.com/user-attachments/assets/23f0274b-2ab7-4792-b8bc-092db4fab8bd" />

After creating your own Branch with all files and manifest.json changes, time to confirm if autoupdate confirms the sha256 changes.

<img width="97" height="25" alt="image" src="https://github.com/user-attachments/assets/addc42bf-e79f-4d03-8a8b-61952dfc90a7" />

Edit config.json and change:

```
{
    "autoUpdateServers": ["https://raw.githubusercontent.com/Miczu/noita-twitch-integration/"],
    "branch": "master",
    "updatelog": true,
    "noselfupdate": false
}
```
``noselfupdate`` should be **false** so auto update starts pulling files from github again.
``branch: ""`` should be the name of your branch where you preparing your PR.
``autoUpdateServers`` update the url and change ``Miczu`` into your github name. You probably don't need to modify anything else, but verify the url in your browser looks like ``https://github.com/{YOUR USER NAME}/Noita-Twitch-Integration/`` for master branch.

If your url has "tree" in it, you probably have different branch name, example: ``https://github.com/Miczu/Noita-Twitch-Integration/tree/TestingBranchSupport``
