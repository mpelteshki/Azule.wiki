# **Installation**

## **MacOS**

### 1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835)

### 2. Clone Azule to your home directory
```
git clone https://github.com/Al4ise/Azule ~/Azule
```

### 3. Import azule-functions to run azule commands

For bash run the following command:

```
echo "source $HOME/Azule/azule-functions" >> ~/.profile
```

For zsh run the following command:

```
echo "source $HOME/Azule/azule-functions" >> ~/.zprofile
```

Note: For changes to take effect, you have to restart your terminal.

### 3. Setup Azule
Run the following command to run the setup:
```
setup-azule
```

## **Linux/WSL**
Working on Ubuntu 20.04
### 1. Clone Azule to your home directory
```
git clone https://github.com/Al4ise/Azule ~/Azule
```

### 2. Import azule-functions to run azule commands
For bash run the following command:

```
echo "source $HOME/Azule/azule-functions" >> ~/.profile
```

For zsh run the following command:

```
echo "source $HOME/Azule/azule-functions" >> ~/.zprofile
```

Note: For changes to take effect, you have to restart your terminal.

### 3. Dependencies
Make sure all the listed dependencies are installed:
`jq git curl rsync xz-utils unzip zip libc++abi-dev`

On Debian-based systems, you can run:
```
sudo apt install jq git curl rsync xz-utils unzip zip libc++abi-dev
```

### 4. Setup Azule
Run the following command to run the setup:
```
setup-azule
```

## **iOS**

### 1. Add all the repos for the required dependencies
```
https://apt.alfhaily.me/
https://repo.packix.com/
https://level3tjg.xyz/repo/
https://apt.bingner.com/
https://cydia.akemi.ai/
```

### 2. Download and Install the Azule package
You can get the [latest release here](https://github.com/Al4ise/Azule/releases/latest).

Note: Initial installation may fail because not all the dependencies are met. Please run through Cydia and install the dependencies before continuing.

# **Uninstall (MacOS/Linux/WSL only)**

### 1. Remove azule-functions from your profile

For bash and zsh, open ~/.zprofile and ~/.profile respectively and remove the following line:

`source $HOME/Azule/azule-functions`

### 2. Delete the Azule repo
```
rm -rf ~/Azule
```