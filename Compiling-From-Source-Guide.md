**Note: Pre-release software is less tested and therefore may contain bugs that cause crashes and/or data loss. Please make sure to back up your OpenEmu library and save your game progress regularly.**

Using the guide below, we will try and walk you through the steps required to download and compile the OpenEmu application from source. You will need a Mac running the latest stable version of [Xcode](https://apps.apple.com/app/xcode/id497799835).

If you have used earlier OpenEmu versions (pre-2.0), please see [Cleaning Up Previous Versions](https://github.com/OpenEmu/OpenEmu/wiki/Compiling-From-Source-Guide#cleaning-up-previous-versions) at the bottom **before** compiling OpenEmu.

## Command Line Install Guide (Advanced users)
Not afraid of the command line? Follow this guide if you already have Xcode or Command Line Tools and want to clone and compile via terminal. Otherwise, please follow the [Visual Install Guide](https://github.com/OpenEmu/OpenEmu/wiki/Compiling-From-Source-Guide#visual-install-guide-easy-mode).

Alternatively, you can easily install the necessary Command Line Tools by following [this guide](https://www.computersnyou.com/2025/). Xcode is still necessary for successful compilation.

### SSH Keys
Please follow [this guide](https://docs.github.com/authentication/connecting-to-github-with-ssh) to set up secure authentication with GitHub’s servers, otherwise you may receive an error similar to this one:
```
Cloning into 'BSNES'...
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights and the repository exists.
fatal: clone of 'git@github.com:OpenEmu/BSNES-Core.git' into submodule path 'BSNES' failed
```

Alternatively, you can force git to use HTTPS when talking to GitHub by typing the following command into your command line:
```
git config --global url."https://github.com".insteadOf git://github.com
```
For more information on what this does, see the [git documentation](https://git-scm.com/docs/git-config#Documentation/git-config.txt-urlltbasegtinsteadOf).

### Cloning & Compiling
```
git clone --recursive https://github.com/OpenEmu/OpenEmu.git
cd OpenEmu
git submodule update --init --recursive
xcodebuild -workspace OpenEmu.xcworkspace -scheme "OpenEmu" -configuration Release
```
The compiled OpenEmu.app binary is located in the default DerivedData path, `~/Library/Developer/Xcode/DerivedData`, within a generated `OpenEmu-...` folder and then inside `Build/Products/Release`.

To compile OpenEmu and the core plugins, change `-scheme "OpenEmu"` to `-scheme "OpenEmu + Cores"`.

## Visual Install Guide (Easy mode)
### Step 1

Download and install the latest version of [Xcode](https://apps.apple.com/app/xcode/id497799835) from the Mac App Store.

<img src="https://user-images.githubusercontent.com/4042863/235174721-ecbb9918-3b52-4c7f-b44c-d94021505ca7.png" alt="Xcode on the Mac App Store" width="882">

### Step 2

**Warning: Do not download the ZIP! It will not work!**

With Xcode downloaded and installed on your Mac, we now need to clone the source code for OpenEmu. 
Install [GitHub Desktop](https://desktop.github.com/) for Mac, then navigate to the [OpenEmu repository](https://github.com/OpenEmu/OpenEmu) and click 'Code' > 'Open with GitHub Desktop'.

<img src="https://user-images.githubusercontent.com/4042863/235174897-aadd1205-e71c-4039-a4b0-d98a7a74c97f.png" alt="Clone Panel" width="361">

In GitHub Desktop, click 'Clone'.

<img src="https://user-images.githubusercontent.com/4042863/235174996-b79bb7e3-53a4-489e-93fc-26a85419e993.png" alt="Clone in GitHub Desktop" width="882">

### Step 3

Once GitHub Desktop has finished cloning, browse to the 'OpenEmu' folder it cloned to.

<img src="https://user-images.githubusercontent.com/4042863/235175256-4f3b13e3-c26b-43fa-b129-e58f5b475505.png" alt="Browse to the OpenEmu Folder" width="882">

### Step 4

Open the 'OpenEmu' folder and browse through the files until you find the Xcode workspace file called 'OpenEmu.xcworkspace'. Double click this file and it should open in Xcode.

<img src="https://user-images.githubusercontent.com/4042863/235175293-f3e25c06-7d18-4249-861d-f7d7cc848c70.png" alt="OpenEmu Folder" width="882">

### Step 5

With Xcode open, you will see a lot of files and 'cores' that make up the OpenEmu application in the left sidebar. At the top of the application, you need to click on the long bar to the right of the branch selector and select the correct 'scheme'.

<img src="https://user-images.githubusercontent.com/4042863/235175368-53dd5cb6-8c78-4f7e-b4df-fac8c5525667.png" alt="The Scheme Bar" width="442">

Click on the left-most portion of this bar, and be sure to scroll through the popovers and select 'OpenEmu' and 'My Mac'.

<img src="https://user-images.githubusercontent.com/4042863/235189740-b2a2c9bc-05c2-4a08-a442-025506228faa.png" alt="Selecting the Correct Scheme" width="297">

### Step 6

With the correct scheme selected in Step 5, you are now ready to compile the application. To do so, either press ⇧⌘I or click on 'Product' > 'Build For' > 'Profiling' in the menu bar. This makes sure that you get a release build that makes use of optimizations.

<img src="https://user-images.githubusercontent.com/4042863/235175445-0b3b5119-5612-4c11-8c63-dfcde9f6dcf8.png" alt="Build for Profiling" width="413">

### Step 7

OpenEmu will now begin compiling. This process might take a while to complete.

<img src="https://user-images.githubusercontent.com/4042863/235175502-8105a984-bc68-4d79-9da5-c1d03e1cf89f.png" alt="OpenEmu Compiling - Status" width="315">

### Step 8

Once Xcode has compiled OpenEmu, simply click on 'Product' > 'Show Build Folder in Finder' in the menu bar, then navigate to 'Products' > 'Release' in Finder and look for 'OpenEmu'.

<img src="https://user-images.githubusercontent.com/4042863/235175553-87ae230d-f790-47bd-8a54-ba6e256dfdef.png" alt="OpenEmu.app Inside the 'Release' Folder" width="882">

You can launch the app directly from this folder or move it over to your Applications folder.

### Step 9

From here, you can begin adding and playing your favorite games and using the application as normal (assuming that the source code you downloaded is in a usable state!)

<img src="https://user-images.githubusercontent.com/4042863/235175610-c641154a-c48f-4fb4-90c5-48d3b3d5ff52.png" alt="OpenEmu: All Fresh & New" width="882">

## Cleaning Up Previous Versions

If you have installed or used earlier versions of OpenEmu, some things have changed that require manual cleanup to ensure proper functionality of OpenEmu 2.0.

### A) Remove older core and system plugins.

Navigate to your `~/Library/Application Support/OpenEmu/Cores/` folder and delete it.

Navigate to your `~/Library/Application Support/OpenEmu/Systems/` folder and delete it (If applicable. This is old and not everyone has this folder).

### B) Remove older key bindings.

Navigate to your `~/Library/Application Support/OpenEmu/Bindings/` folder and delete it.

### C) Remove older preferences

Run the following command in Terminal.app: `defaults delete org.openemu.OpenEmu`

### D) Proceed to Step 1 to compile OpenEmu.
