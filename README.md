<p class='logo'>
  <img alt="logo" src="https://raw.githubusercontent.com/rahul-jha98/PasswordKeeper/image_assets/Logo.svg" width="480">
</p>

> Securely store your passwords in your Google Drive.

**🚀 Checkout the website live at** : https://thepasswordkeeper.netlify.app/

## 📖 Overview
 
Password Keeper is a web app for storing passwords and other account details safely. Your data is **encrypted in the browser** and saved in a **Google Sheet inside your own Google Drive**. It can only be decrypted with a **master password** that you set on your first login.

## 👀 How it looks

<h4>Main Screen</h4>
<img width="780px" src="https://raw.githubusercontent.com/rahul-jha98/PasswordKeeper/image_assets/Home.png" />

<h4>Detail Screen</h4>
<img width="780px" src="https://raw.githubusercontent.com/rahul-jha98/PasswordKeeper/image_assets/Detail.png" />

<h4>Data in Google Sheet</h4>
<img width="780px" src="https://raw.githubusercontent.com/rahul-jha98/PasswordKeeper/image_assets/Sheet.png" />

<h4>Custom Categories</h4>
<img width="780px" src="https://raw.githubusercontent.com/rahul-jha98/PasswordKeeper/image_assets/Category.png" />

## 🛠️ Tools used to build

<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank"> <img align="left" alt="JavaScript" height ="48px"  src="https://raw.githubusercontent.com/rahul-jha98/github_readme_icons/main/language_and_tools/square/javascript/javascript.svg"> </a>
<a href="https://reactjs.org/" target="_blank"> <img align="left" alt="React" height ="48px" src="https://raw.githubusercontent.com/rahul-jha98/github_readme_icons/main/language_and_tools/square/react/react.svg"></a>
<a href="https://material-ui.com/" target="_blank"> <img align="left" alt="Material UI" height ="48px" src="https://raw.githubusercontent.com/rahul-jha98/README_icons/main/language_and_tools/square/material-ui/material-ui.svg"></a>
<a href="https://github.com/rahul-jha98/sheets-database" target="_blank"> <img alt="Material UI" height ="48px" src="https://raw.githubusercontent.com/rahul-jha98/sheets-database/main/docs/assets/imgs/logo.svg"></a>

## ⚡ Main Features
 
- **No backend:** a standalone web app. Data is saved directly in your Google Drive.
- **Encrypted storage:** passwords are encrypted before they are saved, and need your master password to be read.
- **Web based:** access your passwords from any device with a browser.
- **Custom categories:** create categories with your own fields to match your use case.
- **Free and open source:** the full source code is public, so anyone can verify how it works.
 
## 🛠️ Main Technologies
 
| Technology | Used for |
| --- | --- |
| **React 17** | Building the user interface |
| **Material UI (v4)** | Ready-made UI components and icons |
| **Google APIs (gapi-script)** | Google sign-in and access to Google Drive |
| **sheets-database** | Using a Google Sheet as the database |
| **crypto-js** | Encrypting and decrypting password data |
| **Create React App (react-scripts)** | Project setup, dev server and build |
 
## 📦 Dependencies
 
**Runtime**
 
| Package | Version | Purpose |
| --- | --- | --- |
| `react` / `react-dom` | ^17.0.1 | UI library |
| `@material-ui/core` | ^4.11.3 | UI components |
| `@material-ui/icons` | ^4.11.2 | Icons |
| `gapi-script` | ^1.1.0 | Loads and uses the Google API client in the browser |
| `sheets-database` | ^1.0.1 | Reads and writes data in Google Sheets like a database |
| `crypto-js` | ^4.0.0 | Encryption and decryption |
| `react-scripts` | ^4.0.2 | Build tooling (Create React App) |
 
**Development**
 
`eslint`, `babel-eslint`, `eslint-config-airbnb`, `eslint-plugin-import`, `eslint-plugin-jsx-a11y`, `eslint-plugin-react`, `eslint-plugin-react-hooks`: used to keep the code clean and consistent.
 
## 🤔 Why These Technologies?
 
- **Google Sheets as the database:** a single person's passwords will rarely go beyond a few hundred entries, so a Google Sheet is enough. It also removes the need to build and host a backend, and your data stays in your own Drive.
- **React:** a component-based library that makes it easy to build and update a screen with many lists and forms.
- **Material UI:** gives a clean, consistent, responsive design without writing all the CSS by hand.
- **crypto-js:** a well-known JavaScript library, so encryption can run fully in the browser and plain-text passwords never leave the device.
- **gapi-script and sheets-database:** the simplest way to connect a frontend-only app to Google's sign-in and Sheets REST API.
- **Create React App:** a ready setup for development and production builds, so the focus can stay on the app itself.
 
## 🧩 Challenges This Project Solves
 
- **Storing passwords without running a server:** the app uses the user's own Google Drive, so there is no server to host, maintain or trust.
- **Keeping stored passwords private:** data is encrypted before it is saved, so only someone with the master password can read it, even if they open the Google Sheet.
- **Access from anywhere:** unlike managers that keep data only on one phone, this is web based and works on any device.
- **Different kinds of accounts need different details:** custom categories with custom fields let users store anything from a login to a card or a note.


## 🤔 Why Google Sheet?
For storing all the encrypted passwords a Google Sheet stored in your Google Drive is used as a database. The reason for choosing this approach is that since the Google Sheet will only store the passwords of a singe person and the number of passwords a will hopefully never be more than hundred. Thus, there is not much performace harm in using Google Sheet to store data. 
But the benefit of using Google Sheet is that it completely removes the need for a backend. Since, Google provides REST API to manipulate Google Sheet the web-app could directly interact with data stored in Google Sheet.


## 🔥 Challenges I Faced
 
### 1. Setting up the tools and running the project
 
- **Problem:** Yarn was not installed on my machine, and `yarn install` showed many warnings. After that, `yarn start` failed on a newer Node.js version with the error `digital envelope routines::unsupported`.
- **What I tried:** I searched the error message and found that it comes from the old `react-scripts 4` not working with the newer OpenSSL used in recent Node.js versions.
- **Solution:** I installed Yarn and fixed the error either by switching to Node 16 or by setting `NODE_OPTIONS=--openssl-legacy-provider`. The install warnings were harmless and could be ignored.
- **What I learned:** Old projects depend on specific tool versions, so checking the Node.js version is the first thing to do when a project will not start.
 
### 2. Configuring Google Cloud (project, OAuth and API key)
 
- **Problem:** The app could not sign in or reach Google Drive. I had to create a Google Cloud project, enable the right APIs, set up the OAuth consent screen, and create an API key and OAuth Client ID.
- **What I tried:** I followed the setup steps one by one and read the error messages from the browser console.
- **Solution:**
  - I added `http://localhost:3000` (and later the live Netlify URL) to the **Authorized JavaScript origins**. Without it, sign-in failed with an origin error.
  - While the app was in testing mode, only accounts added as **Test users** could log in, so I added my Google account there.
  - I fixed the **API key restrictions**, because a wrongly restricted key made requests fail.
- **What I learned:** Google Cloud settings must match the exact URL the app runs on, and small mistakes in them show up as login or request errors.
 
### 3. Environment variables and keeping keys safe
 
- **Problem:** The values in my `.env` file were not being picked up, and the live site did not work even though it worked locally.
- **What I tried:** I checked the variable names and compared my local setup with my Netlify settings.
- **Solution:**
  - Create React App only reads variables that start with `REACT_APP_`, so I renamed them accordingly.
  - I had to **restart `yarn start`** after every change to `.env`.
  - `.env` is not uploaded to GitHub, so I added the same variables in **Netlify** settings and redeployed.
  - I kept real keys out of the repository by using `.env.sample` for the structure and leaving `.env` in `.gitignore`.
- **What I learned:** Secrets must never be pushed to GitHub, and every environment (local and live) needs its own configuration.
 
## 🔧 Run Locally
 
**Requirements:** [Node.js](https://nodejs.org/) and [Yarn](https://classic.yarnpkg.com/en/docs/install)
 
1. **Clone the repository**
 
   ```bash
   git clone https://github.com/nazmuldebugs/passwordkeep.git
   cd passwordkeep
   ```
 
2. **Install dependencies**
 
   ```bash
   yarn install
   ```
 
3. **Set up environment variables**
 
   - Copy `.env.sample` to a new file named `.env`.
   - Go to the [Google Cloud Console](https://console.cloud.google.com/apis/dashboard) and create a project.
   - Enable the Google Drive API (and the Google Sheets API if asked), then create an **API key**.
   - Configure the **OAuth consent screen** and create an **OAuth Client ID**.
   - Put the API key and Client ID into the `.env` file.
 
4. **Start the app**
 
   ```bash
   yarn start
   ```
 
   Open [http://localhost:3000](http://localhost:3000) in your browser.
 
**Other scripts**
 
| Command | What it does |
| --- | --- |
| `yarn start` | Runs the app in development mode |
| `yarn build` | Creates a production build |
| `yarn test` | Runs the test runner |
 
## 🔗 Links
 
- 🌐 Live demo: [thepasswordkeeper.netlify.app](https://thepasswordkeeper.netlify.app/)
- 💻 Source code: [github.com/nazmuldebugs/passwordkeep](https://github.com/nazmuldebugs/passwordkeep)
- 📧 Contact: srshuvo6567@gmail.com
- 🔗 LinkedIn: [linkedin.com/in/nazmulhassanshuvo](https://www.linkedin.com/in/nazmulhassanshuvo)