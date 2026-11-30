# Secret Message

A small web app built with **vanilla JavaScript** that lets you write a message, turn it into a hidden (encoded) link, and share it. Whoever opens the link can read the message.

**[Try it live](https://blacktrecks.github.io/secret-message-js-1.0/)**

![Secret Message screenshot](screenshot.png)

> 📌 **Early project.** This repo is kept public to show where I started. It is no longer actively maintained.

---

## How it works

1. Type your message and generate a link
2. The message is encoded and stored inside the link itself
3. Share the link with someone
4. When they open it, the message is decoded and shown to them

No server and no database are involved: everything happens in the browser.

> ⚠️ **Note:** encoding is not encryption. Anyone who has the link can read the message, so don't use this for anything truly private.

## Features

- Encodes a message into a shareable link
- Decodes and displays the message when the link is opened
- Runs entirely in the browser, with no backend and no dependencies
- Written in plain JavaScript, with no frameworks or libraries

## Built with

- **JavaScript (ES6)**: encoding/decoding and DOM updates
- **HTML5**: page structure and styling

## Project structure

```
secret-message-js-1.0/
├── index.html      # Page structure
├── index.js        # Encode/decode logic
├── .gitignore
├── LICENSE
└── README.md
```

## Getting started

No installation is needed.

1. Clone the repository
   ```bash
   git clone https://github.com/Blacktrecks/secret-message-js-1.0.git
   ```
2. Open the folder
   ```bash
   cd secret-message-js-1.0
   ```
3. Open `index.html` in your browser (or use the VS Code "Live Server" extension).

## What I learned

- Reading and writing the page URL from JavaScript (`window.location`)
- Encoding and decoding text in the browser
- Handling form input and updating the page dynamically
- The difference between encoding and encryption
- Deploying a static site with GitHub Pages

## Credits

I learned the idea and structure of this project by following an online JavaScript tutorial. The adjustments and deployment are mine.

## Ideas for the future

- [ ] Add real encryption with a password (for example with the Web Crypto API)
- [ ] Add a "copy link" button
- [ ] Add an expiry or a one-time view option
- [ ] Improve the design and the mobile layout
- [ ] Rebuild it with React

## License

Distributed under the **GPL-3.0** license. See [`LICENSE`](LICENSE) for details.

## Author

**Roman Petrică** ([@Blacktrecks](https://github.com/Blacktrecks))
Computer Science student at USV Suceava

🌐 [blacktrecks.site](https://blacktrecks.site/)
