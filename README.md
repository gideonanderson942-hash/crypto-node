# Node liveness: Exchange liveness check

Adds passive liveness to account checks on a trading app. This is the Node liveness version, written in JavaScript.

Liveness runs on the selfie before the user reaches the document step.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
