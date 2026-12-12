# React + Vite single-page app with a small Node server, not Next.js

Nearly all the work (line-in capture, note detection, synthesis, the falling-notes and sheet-music views) runs in the browser for one local player, so server rendering buys nothing. We use a React + Vite single-page app plus a small Node server that only stores Songs, key profiles, settings and stats in SQLite, all in one Docker container. Next.js was considered for its single project for screens and API, and rejected because its server features would go unused and it adds friction with AudioWorklets and Web Workers.
