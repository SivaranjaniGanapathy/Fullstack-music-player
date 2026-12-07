<div align="center">

# 🎵 Synthesia — Full Stack Music Player

*Discover. Stream. Enjoy.*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Listen_Now-7C3AED?style=for-the-badge&logo=netlify&logoColor=white)](https://wsa-synthesia-app.netlify.app/)

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Jamendo](https://img.shields.io/badge/Music-Jamendo_API-7C3AED)

</div>

## 📌 Project Overview

Synthesia is a full-stack music streaming web application that brings music discovery, interactive playback and personalized listening into a single interface. It integrates the Jamendo API to retrieve music dynamically, allowing listeners to explore tracks by mood and genre without maintaining a local audio library.

## 🚀 Live Demo

**[Launch Synthesia](https://wsa-synthesia-app.netlify.app/)** — hosted on Netlify.

Browse music from the home page, or sign in to access search and favourites.

## ✨ Key Features

| Feature | Description |
| --- | --- |
| Music discovery | Browse Workout, Chill, Happy, Relaxing and Rock collections. |
| Dynamic search | Find tracks using music tags with results updated as the user types. |
| Audio playback | Play, pause, skip tracks and seek through the playback timeline. |
| Playback customization | Adjust volume and speed, mute audio, shuffle and repeat tracks. |
| Personalized favourites | Save and revisit favourite songs through a user account. |
| Account management | Register, sign in, edit profile details and recover passwords by email. |
| Responsive interface | Layouts designed for different screen sizes. |

## 🛠️ Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| State management | React hooks, Redux Toolkit |
| Music integration | Jamendo API |
| Frontend hosting | Netlify |

## 🔄 Application Workflow

```mermaid
flowchart LR
    U[Listener] --> F[React interface]
    F --> B[Node.js backend]
    B --> J[Jamendo API]
    J --> B
    B --> F
    F --> P[Audio player]
    B <--> D[(MongoDB)]
```

The frontend displays music collections and playback controls. The backend retrieves track information from Jamendo and manages user accounts and favourites in MongoDB. Audio is played through the browser using the track's streaming URL.

## 📂 Project Structure

```text
Fullstack-music-player/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/    # Interface, authentication and player controls
│   │   ├── hooks/         # Audio playback logic
│   │   ├── pages/         # Main application page
│   │   ├── redux/         # Application state
│   │   └── css/           # Interface styling
│   └── package.json
├── backend/
│   ├── config/            # Service and database configuration
│   ├── controllers/       # Account and music operations
│   ├── middleware/        # Authentication checks
│   ├── models/            # User and favourites data
│   ├── routes/            # Application endpoints
│   ├── utils/             # Email utility
│   ├── index.js
│   └── package.json
└── README.md
```

## 💡 Key Learnings

- Connecting frontend interfaces with backend services.
- Retrieving and displaying dynamic data using an external API.
- Managing audio playback and application state.
- Working with user accounts and database-backed features.
- Designing responsive interfaces and deploying a web application.

## 🔮 Future Enhancements

- Custom user-created playlists.
- Recently played tracks and listening history.
- Improved music discovery and personalized recommendations.

## 🎧 Acknowledgements

Music and track metadata are provided through the [Jamendo API](https://developer.jamendo.com/). Tracks remain subject to their respective licensing terms.

Developed as a learning project during the WebStack Academy full-stack development internship.

---

**Developer:** [Sivaranjani G](https://github.com/SivaranjaniGanapathy)
