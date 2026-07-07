<div align="center">

# 🎶 SyncTube

**Real-time collaborative music streaming — search, host, and listen to Spotify tracks in sync with friends.**

![Next.js](https://img.shields.io/badge/-Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Spotify API](https://img.shields.io/badge/-Spotify_API-1DB954?style=for-the-badge&logo=spotify&logoColor=white)
![NextAuth](https://img.shields.io/badge/-NextAuth.js-000000?style=for-the-badge&logo=auth0&logoColor=white)

[Live Demo](https://sync-tube-seven.vercel.app/) · [Report a Bug](https://github.com/prn9v/SyncTube/issues)

</div>

<br/>

## About

**SyncTube** is a real-time music synchronization platform that lets a
group of people search, preview, and listen to Spotify tracks together in
one shared session — instead of everyone scrolling their own app in
silence. Built with Next.js and integrated directly with the Spotify Web
API.

<br/>

## 🚀 Features

- 🔍 **Real-time Spotify Search** — search tracks, artists, and playlists using Spotify's API
- 🎵 **Music Player** — preview Spotify tracks with integrated playback controls
- 👥 **Group Sessions** — host or join synchronized listening rooms with friends
- 🔐 **Authentication** — secure login and session management via NextAuth
- 📱 **Responsive UI** — clean, modern interface inspired by Spotify's own design language, built with Tailwind CSS + shadcn/ui

<br/>

## 🛠️ Tech Stack

| Layer | Choice |
|---|---|
| Framework | Next.js |
| Auth | NextAuth.js |
| Database | MongoDB *(optional — for persisting user/session data)* |
| Music Data & Playback | Spotify Web API |
| Styling | Tailwind CSS, shadcn/ui |
| Language | JavaScript |

<br/>

## ✅ Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- A [Spotify Developer account](https://developer.spotify.com/dashboard) with an app registered (for your Client ID / Secret)
- [MongoDB](https://www.mongodb.com/) — optional, only needed if you want session/user data to persist

<br/>

## ⚙️ Getting Started

```bash
git clone https://github.com/prn9v/SyncTube.git
cd SyncTube
npm install
```

Create a `.env.local` file in the project root with your own credentials:

```bash
# Spotify Developer App (developer.spotify.com/dashboard)
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret

# NextAuth
NEXTAUTH_SECRET=your_random_secret
NEXTAUTH_URL=http://localhost:3000

# MongoDB (optional)
MONGODB_URI=your_mongodb_connection_string
```

> ⚠️ Double-check these variable names against what's actually read in the
> codebase (e.g. inside your NextAuth config / API routes) before relying on
> this list — adjust names here to match exactly.

Then run the dev server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

<br/>

## 📁 Project Structure

```
.
├── public/              # Static assets
├── src/                 # Application source
├── components.json      # shadcn/ui configuration
├── jsconfig.json
├── next.config.mjs
└── package.json
```

<br/>

## ☁️ Deployment

Deployed on [Vercel](https://vercel.com) — push to `main` and connect the
repo at [vercel.com/new](https://vercel.com/new) for zero-config deploys.
Remember to add the same environment variables from `.env.local` to your
Vercel project settings.

<br/>

## 📄 License

For personal/educational use.

---

<div align="center">
Built by <a href="https://github.com/prn9v">Pranav Deshmukh</a>
</div>
