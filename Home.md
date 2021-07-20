# **Installation**

## **MacOS**

### 1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835)

### 2. Set the $AZULE environment variable

zsh: `echo "export AZULE=~/Azule" >> ~/.zprofile`

bash: `echo "export AZULE=~/Azule" >> ~/.profile`

fish: `set -gx AZULE ~/Azule`


Note: For changes to take effect, you have to restart your terminal.

### 3. Cloning and Setting Up Azule
`git clone --recursive https://github.com/Al4ise/Azule $AZULE`

`chmod +x $AZULE/Install`

`$AZULE/Install`

## **Linux/WSL**
Confirmed to work on Debian

### 1. Set the $AZULE environment variable

zsh: `echo "export AZULE=~/Azule" >> ~/.zprofile`

bash: `echo "export AZULE=~/Azule" >> ~/.profile`

fish: `set -gx AZULE ~/Azule`

Note: For changes to take effect, you have to restart your terminal.

### 2. Dependencies
Make sure all the listed dependencies are installed:
`jq git curl rsync xz-utils unzip zip zstd`

On Debian-based systems, you can run
`sudo apt install jq git curl rsync xz-utils unzip zip zstd`

### 3. Cloning and Setting Up Azule
`git clone --recursive https://github.com/Al4ise/Azule $AZULE`

`chmod +x $AZULE/Install`

`$AZULE/Install`

## **iOS**

### Download and Install the deb from [Releases](https://github.com/Al4ise/Azule/releases/latest) on your iOS device
