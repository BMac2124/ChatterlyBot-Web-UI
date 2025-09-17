# ChatterlyBot Web UI

ChatterlyBot is a lightweight chatbot web interface currently integrated with **Dialogflow** through an embedded iframe.  
The project is hosted on **Firebase Hosting**, providing easy public access.

---

## Current Features

- Clean, simple, and responsive web UI
- Embedded Dialogflow chatbot
- Works on desktop and mobile
- Secure hosting via Firebase Hosting

---

## Future Development Plans 🚀

### 1. OpenAI Integration
- Integrate **OpenAI GPT models** to enhance conversation quality.  
- Implement a backend service (Node.js, Python/Flask, or FastAPI) to securely handle API requests.  
- Support smarter responses with memory and context management.

### 2. Dynamic Chat Interface
- Transition from static iframe to a **custom chat widget** with HTML, CSS, and JavaScript.  
- Store chat history in the browser (`localStorage`) or sync with Firebase Firestore.  
- Add features like typing indicators, timestamps, and enhanced styling for a modern chat experience.

### 3. Deployment Improvements
- Enable **continuous deployment** from GitHub to Firebase Hosting.  
- Securely store API keys using environment variables.  
- Allow seamless switching between Dialogflow and OpenAI backends.

---

## Deployment Instructions

1. The web files are located in the `public` folder.  
2. Firebase configuration files (`firebase.json` and `.firebaserc`) are included.  
3. To deploy to Firebase Hosting:
   ```bash
   firebase deploy --only hosting
Tech Stack
Frontend: HTML, CSS (vanilla)

Chatbot: Dialogflow (current), OpenAI API (future)

Hosting: Firebase Hosting

Notes
Visit the live site at: https://chatterlybot.web.app/

Currently working on iframe issues — updates and resolution will be included in the next iteration.
