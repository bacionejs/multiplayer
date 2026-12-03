<img width="100%" alt="2 phones playing game" src="https://github.com/user-attachments/assets/7e0cf2a3-02ba-4eee-b936-75754d2e3f57" />


**Serverless multiplayer via webrtc/camera/barcode (*no* signal/stun/turn servers)**  

This project is mainly about the serverless technique used and the sample game merely provides an end-to-end explanation  

---

**Needs two Android Chrome phones on the same hotspot**  

After the camera/barcode `Handshake`, optionally paste your own game into the app and `Play` head-to-head with your family at home  

[Try It](https://bacionejs.github.io/multiplayer) (includes sample game 🎮)

---

**No server. No external dependencies**  

The source-code fits on a 3x5 card (excludes sample game)  

<a href="https://bacionejs.github.io/bacionejs/viewsource.html?file=https://raw.githubusercontent.com/bacionejs/multiplayer/main/index.html" target="_blank"><img width="200" src="https://github.com/user-attachments/assets/ca89fb14-d733-4852-845c-2bdf1c71ddb9" /></a>

---

> [!WARNING]
> This project is an experimental proof of concept rather than a production application, built so two family members sitting on the couch at home on the same hotspot can quickly whip up a small game and play head-to-head without setting up a custom local game server. Pasted games are meant to be standalone and talk strictly over the existing WebRTC data channel rather than needing external network access or persistent storage. Pasted code runs inside an unsandboxed `srcdoc` iframe with page-origin access (including `localStorage` and network calls) and receives the live `link` object directly instead of using a `postMessage` bridge, while pressing `Play` sends the code straight to the connected peer. Tip: paste `samplegame.js` into an AI to generate a different game you can paste in right away. Only run code you trust, since your little brother could paste a script that messes with your stuff. I encourage you to fork the repo and add security features, but for real multi-user or untrusted isolation you might as well create a traditional game server.
> 
