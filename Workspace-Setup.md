## Prerequisites

First, install the Expo app onto your mobile device and sign up. The Expo app will allow you to easily run the app on your phone.

### Windows

Install Git from [here](https://git-scm.com/download/win). Specifically, the 64bit standalone installer.

Install NodeJS from [here](https://nodejs.org/en/download).

Install your preferred text editor.

### MacOS

Install Homebrew from [here](https://brew.sh/). This adds a package manager similar to the ones found on Linux. It will make your life easier.

Install NodeJS via Homebrew using this command:

```bash
brew install node
```

Install your preferred text editor.

Optionally install a better terminal from [here](https://iterm2.com/).

### Linux

Install Git and NodeJS via your package manager using the following commands:

#### Debian/Ubuntu-based Distributions

```bash
sudo apt install git nodejs 
```

#### Arch-based Distributions

```bash
sudo pacman -S git nodejs
```

## Workspace Setup

1. Open a terminal and clone the repo to a desired location on your machine.
2. In the same terminal enter into the repo directory and run `npm i`. This installs the dependencies required to run the app. You may need to additionally run `npm i expo`
3. Run the application by running the command `npx expo`. This will launch the development server. From this point, you can connect to the server from your Expo app on your device. To shutdown the development server, hit Ctrl+C.