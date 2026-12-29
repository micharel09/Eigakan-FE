# Eigakan · Watch parties and video calls

Eigakan is a movie streaming platform built as a graduation project at FPT University. This repository contains the React frontend. Viewers can browse movies, save a watchlist and watch a film together while talking on a video call.

[Project overview and gallery](https://quantm.is-a.dev/projects/eigakan-movie-sharing-platform)

## How a watch party works

1. The host plays or pauses the movie. The [watch room](src/pages/WatchTogether/WatchTogether.jsx) sends the action through SignalR so other players follow.
2. Players can drift apart even when they start together. The host periodically shares the playback position. Each playing client compares that position with its own and corrects the difference when it exceeds the tolerance.
3. The [PeerJS hook](src/hooks/usePeer.js) creates a peer for the viewer. The watch room uses it to place and answer calls, letting people talk without leaving the movie.

## Other workflows

- Viewers can search and filter movies, manage a profile and watchlist, and leave reviews and ratings.
- Publishers use the [upload form](src/pages/Publisher/Movie/UploadFormPublisher.jsx) to add movie content.
- Advertisers use the [media management screen](src/pages/Advertiser/MediaManagement/MediaManagement.jsx) to review their advertising assets. The [router](src/routers/routes.jsx) restricts this screen to advertiser accounts.

## Run the frontend

Use Node.js and npm from the repository root.

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. The frontend uses React and Tailwind CSS. Sign-in, media playback and shared rooms depend on the project API, media services and real-time endpoints. Starting Vite alone does not start those services.

## Verify a watch party

With the services available, join the same room from two separate browser sessions. Play and pause as the host and check that the other player follows. During playback, move the host forward and check that the other viewer catches up. Allow camera and microphone access on both sides to check the call.

Run `npm run lint` for ESLint and `npm run build` for the production bundle. Use `npm run preview` to inspect the built frontend.


