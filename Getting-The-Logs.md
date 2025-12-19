### TLDR

Please send the log files in `C:\Users\*your_windows_user_name*\AppData\Local\Packages\PlayandBuild.10365195AA1EC_yrn53915cype8` `LocalCache` and `LocalState`:

<img alt="image" src="https://github.com/user-attachments/assets/03a616b1-3b2a-49f1-8bdb-159ef3b7a3f3" />

Also, if possible, please take a look at the Windows Event Viewer to see if there is any exception thrown by the application and send as well.

<img width="2532" height="1490" alt="image" src="https://github.com/user-attachments/assets/b94db070-763f-4342-bcd4-2f0a24cbed9b" />


### Log Location

To help fix bugs, please send me the log of the app. There are 2 log files to grab, one is the "front-end" widget log, and the other is the "back-end" helper log.

First, open your %USERPROFILE% folder, it's usually in `C:\Users\*your_windows_user_name*\AppData\Local`. The `AppData` folder is hidden by default, so you'll need to enable the `Show hidden files and folders` option in your Windows Explorer settings. Another way is to press Windows + R, and paste `%LOCALAPPDATA%` into the text box and press OK.

<img alt="image" src="https://github.com/user-attachments/assets/94d44dc3-4673-47bd-938f-35adfe909870" />

Now navigate to `Packages`, and then `PlayandBuild.10365195AA1EC_yrn53915cype8` folder, there will be 2 folders `LocalCache` and `LocalState` that contain log files. Please send these files along with the bug reports.

<img alt="image" src="https://github.com/user-attachments/assets/e94d9490-9891-4a8b-bfd1-9a88b6a5f982" />