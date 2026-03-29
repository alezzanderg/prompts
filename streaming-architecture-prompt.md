# Streaming Architecture Prompt

> Copy and paste this prompt into any AI coding assistant to replicate a two-layer real-time streaming system (SSE + WebSocket + FFmpeg relay).

---

```
I want to add a two-layer real-time streaming system to my [Express + React + TypeScript] project.

## Layer 1: Server-Sent Events (SSE) for real-time event broadcasting

### Backend (Express)
Create a file `server/stream-broadcaster.ts`:
- Maintain an in-memory Map: `roomId (string) → Set<Express Response>`
- Export three functions:
  - `addSseClient(roomId, res)` — adds a client to the room
  - `removeSseClient(roomId, res)` — removes a client from the room
  - `broadcastToRoom(roomId, data: object)` — serializes data as `data: ${JSON.stringify(data)}\n\n` and writes to all clients in that room

In `server/routes.ts`, add a GET endpoint `/api/events/:roomId`:
- Set headers: `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`
- Call `addSseClient(roomId, res)`
- Send a heartbeat comment `": heartbeat\n\n"` every 15 seconds via `setInterval`
- On `req.on("close")`, call `removeSseClient(roomId, res)` and clear the interval

Whenever state changes (new entry, status update, winner picked, etc.), call
`broadcastToRoom(roomId, { type: "event_type", ...payload })` from any route or service.

### Frontend (React)
In any component that needs live updates:
- Create an `EventSource` pointing to `/api/events/:roomId`
- Listen with `es.onmessage = (e) => { const data = JSON.parse(e.data); handle(data) }`
- On component unmount, call `es.close()`

---

## Layer 2: WebSocket + FFmpeg relay (browser → RTMP live streaming)

### Prerequisites
- `ffmpeg` must be installed on the server (`apt install ffmpeg`)
- Install `ws` package: `npm install ws`

### Backend (Express + Node.js)
Create a file `server/stream-relay.ts`:

- Import `WebSocketServer, WebSocket` from `ws` and `spawn` from `child_process`
- Define RTMP base URLs:
  ```ts
  const RTMP_BASES = {
    twitch: "rtmp://live.twitch.tv/app/",
    youtube: "rtmp://a.rtmp.youtube.com/live2/",
    facebook: "rtmp://live-api-s.facebook.com:443/rtmp/",
    tiktok: "rtmp://push.tiktokcdn-us.com/live/",
  }
  ```
- Export `attachStreamRelay(server: http.Server)`:
  - Create `WebSocketServer({ server, path: "/ws/stream" })`
  - On each `connection`, track a `session: { ffmpeg, startedAt } | null`
  - On first **text** message, parse JSON for `{ type: "init", platform, streamKey, customRtmp? }`:
    - Build `rtmpUrl = rtmpBase + streamKey`
    - Spawn FFmpeg with this command:
      ```
      ffmpeg
        -fflags +genpts+discardcorrupt
        -f webm -i pipe:0
        -c:v libx264 -preset veryfast -tune zerolatency
        -maxrate 3000k -bufsize 6000k -pix_fmt yuv420p -g 60
        -c:a aac -b:a 128k -ar 44100
        -f flv <rtmpUrl>
      ```
    - Pipe ffmpeg stderr lines back to client: `ws.send(JSON.stringify({ type: "ffmpeg_log", line }))`
    - On ffmpeg close: send `{ type: "stopped" }` or `{ type: "error", code }`
    - Send `{ type: "ready" }` to client
  - On **binary** messages: write directly to `ffmpeg.stdin` if writable
  - On `ws.close`: call `ffmpeg.stdin.end()`, then `ffmpeg.kill("SIGTERM")` after 2 seconds

In `server/index.ts`:
- Import and call `attachStreamRelay(httpServer)` after creating the HTTP server

### Frontend (React)
In your go-live page/component:

1. **Capture canvas as video stream**:
   ```ts
   const stream = canvasRef.current.captureStream(30) // 30fps
   ```
   Or capture screen/webcam with `navigator.mediaDevices.getUserMedia()`

2. **Start MediaRecorder on the stream**:
   ```ts
   const recorder = new MediaRecorder(stream, { mimeType: "video/webm;codecs=vp8,opus" })
   ```

3. **Open WebSocket and send init message**:
   ```ts
   const ws = new WebSocket(`wss://${location.host}/ws/stream`)
   ws.onopen = () => {
     ws.send(JSON.stringify({ type: "init", platform: "twitch", streamKey: "live_xxx" }))
   }
   ```

4. **Pipe MediaRecorder chunks into WebSocket**:
   ```ts
   recorder.ondataavailable = (e) => {
     if (e.data.size > 0 && ws.readyState === WebSocket.OPEN) {
       ws.send(e.data) // binary frame
     }
   }
   recorder.start(250) // chunk every 250ms
   ```

5. **Handle server messages**:
   ```ts
   ws.onmessage = (e) => {
     const msg = JSON.parse(e.data)
     if (msg.type === "ready") setIsLive(true)
     if (msg.type === "ffmpeg_log") appendLog(msg.line)
     if (msg.type === "error") handleError(msg.code)
     if (msg.type === "stopped") setIsLive(false)
   }
   ```

6. **Stop streaming**:
   ```ts
   recorder.stop()
   ws.close()
   ```

---

## Integration points
- Call `broadcastToRoom()` from SSE layer whenever an event happens that the stream overlay should reflect
- The overlay page reads SSE events and updates the UI in real time (entry count, winner reveal, etc.)
- The go-live page simultaneously receives SSE events (to update a live canvas overlay) AND sends video via WebSocket

---

## Key notes
- Use `http.createServer(app)` explicitly so both Express and WebSocketServer share the same port
- FFmpeg must support libx264 — verify with `ffmpeg -codecs | grep libx264`
- For HTTPS/WSS on production, the WebSocket upgrade goes through the same TLS termination as HTTP
- SSE connections stay open indefinitely — always clean up on `req.close` to prevent memory leaks
- WebSocket sessions must be cleaned up on disconnect — track `Map<WebSocket, RelaySession>`
- MediaRecorder `mimeType` must be supported by the browser — check with `MediaRecorder.isTypeSupported("video/webm;codecs=vp8,opus")`
```

---

## How to customize this prompt

| Placeholder | Replace with |
|---|---|
| `[Express + React + TypeScript]` | Your actual stack (e.g. Fastify + Vue, NestJS + Next.js) |
| `roomId` | Your domain concept (e.g. `raffleId`, `channelId`, `sessionId`) |
| SSE event types | Your actual events (`entry_added`, `status_changed`, `winner_selected`, etc.) |
| RTMP platforms | Remove platforms you don't need, add others |
| `30fps` / `250ms` chunks | Tune for your quality vs latency tradeoff |

## When to add auth to the WebSocket

If your stream relay should be protected, validate a token inside the `init` message handler **before** spawning FFmpeg:

```ts
if (msg.type === "init") {
  const user = verifyToken(msg.token)
  if (!user) { ws.close(4001, "Unauthorized"); return }
  // proceed with ffmpeg spawn...
}
```

## Architecture diagram

```
Browser
  │
  ├── EventSource ──────────────────► GET /api/events/:roomId (SSE)
  │                                         │
  │                                   stream-broadcaster.ts
  │                                   broadcastToRoom() ◄── any route/service
  │
  └── WebSocket ────────────────────► WS /ws/stream
        │  [text] { type:"init" }           │
        │  [binary] WebM frames ──────► ffmpeg stdin
        │                                   │
        │  ◄── { type:"ready" }        ffmpeg transcode
        │  ◄── { type:"ffmpeg_log" }        │
        │  ◄── { type:"stopped" }      RTMP push
                                            │
                                    Twitch / YouTube
                                    Facebook / TikTok
```
