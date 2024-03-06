## Introduction
This guide is intended for developers looking to set up and run the mobile application using Expo.

## Installing Expo

### Step 1: Install Expo CLI
To get started with Expo, you need to have Node.js installed on your machine. Install the Expo CLI (Command Line Interface) globally by running:

```bash
npm install -g expo-cli
```

### Step 2: Download Expo Client App
Download the Expo client app on your iOS or Android device from the respective app store:

- iOS App Store: Search for "Expo Go"
- Google Play Store: Search for "Expo Go"

## Installing the Mobile App

### Step 1: Clone the Repository
Clone the mobile app repository to your local machine using your preferred method (SSH or HTTPS). Navigate to the desired folder and run:

```bash
git clone [repository_url](https://github.com/uiowaSEP2024/001_DisAv.git)
```

### Step 2: Install Dependencies
Navigate to the `/mobile` folder within the cloned repository, and install all required libraries using yarn:

```bash
cd /path/to/repository/mobile
yarn install
```

## Running the App

### Start the Expo App
Once all the dependencies are installed, you can start the Expo app by running:

```bash
npx expo start
```

This command will open a new tab in your default web browser with the Expo developer tools.

## Running the App on Your Mobile Device

### Step 1: Connect to the Same Network
Ensure that your computer and mobile device are connected to the same Wi-Fi network.

### Step 2: Open the Project with Expo Client
Open the Expo client app on your mobile device and scan the QR code provided by the Expo developer tools in the web browser. This will open the app on your device for testing.

### Helpful Hints
- Ensure that any firewall or security settings on your computer allow for network connections from your mobile device.
- If you encounter issues with `yarn install`, you can try deleting the `node_modules` folder and the `yarn.lock` file before running `yarn install` again.
- Always check the compatibility of the libraries with the version of Expo you are using.
