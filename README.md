# 🚪 AI P2P Escape Room

This is a **pure frontend, serverless** text-based escape room game. It uses [PeerJS](https://peerjs.com/) to establish peer-to-peer (P2P) connections between players and integrates the **Google Gemini API** to act as an omniscient AI Game Master.

## ✨ Features

* 🔗 **Pure Frontend P2P Connection**: Everything runs on a single index.html file. Player data and chat messages are synced via WebRTC directly between browsers without going through any third-party backend database, highly protecting your privacy.
* 🤖 **AI Game Master**: Strictly manages item distribution and sound effect triggers without easily spoiling the game. Supports intelligent model fallback and error handling.
* 🧠 **AI Dynamic Scenario Generation**: Besides the built-in "Locked Midnight Study" scenario, the host can input any crazy customized theme (e.g., "Spaceship Oxygen Leak"). The AI will automatically generate a brand-new scenario, locations, and logic puzzles on the fly!
* 📱 **Mobile-First Experience**:
  * **No-Typing Shortcuts**: Click on "Locations" and "Items" to automatically combine actions.
  * **Haptic Feedback**: Experience immersive vibrations on mobile devices when successfully solving puzzles, entering wrong passwords, or when the timer is ticking down.
* 🏆 **Hilarious Post-Game Report**: Upon successful escape, the AI summarizes the entire chat history and generates a funny one-line review for the team, along with exclusive "humorous titles" for each player. 
* 🛡️ **Security First**: No API Keys are hardcoded. Your key is only saved locally in the host's browser via localStorage.

## 🎮 How to Play

### Host
1. Prepare a Google Gemini API Key.
2. Enter the game lobby, input your nickname, and paste your API Key.
3. (Optional) Enter a custom theme and click "✨ AI Dynamic Scenario" to generate a unique story.
4. Click "Create Room" and share the generated **4-digit Room ID** with your friends.
5. Wait for your teammates to join, then click "Start Game".

### Guest (Teammate)
1. **No API Key required**.
2. Go to the game lobby and switch to the "Join Room (Guest)" tab.
3. Input your nickname and the **4-digit Room ID** provided by the host.
4. Click "Join Room" and wait for the host to start the game.

## 🛠️ Tech Stack
* **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Networking**: PeerJS (WebRTC)
* **AI Model**: Google Gemini 2.5 Flash (utilizing JSON Mode for structured output)
* **Audio**: Web Audio API (real-time synthesis via OscillatorNode, no external audio files required)

## 🚀 Deployment
No Node.js or build tools needed. Just push this project to GitHub and enable **GitHub Pages** to play it directly as a static website!