# Privacy and offline use

## Your files stay on your device

Every tool opens, processes and saves files inside your browser tab. The sites have no server to
send files to, and each page tells the browser to refuse any network request to another site
(a Content Security Policy with `connect-src 'self'`), so even a bug couldn't send your file
anywhere. The technical details are in
[docs/privacy.md](https://github.com/ahmmedrejowan/kmra.dev/blob/main/docs/privacy.md).

AI features (removing backgrounds, finding faces, reading text) download their model from the
same site the first time and run on your device.

## Camera, screen and microphone

Only the tools that need them can ask: the QR scanner for the camera, the screen recorder for
screen capture, and the recorders and tuner for the microphone. Your browser asks you first.

## Offline

Once you've opened a site, its pages are saved by your browser and keep working without a
connection. The biggest parts (the video engine, AI models and OCR languages) download the first
time you use them, so open those tools once while you're online.

## Analytics

The sites count page views with Vercel Web Analytics: no cookies, and never your file names or
contents.
