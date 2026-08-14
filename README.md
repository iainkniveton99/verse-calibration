# Hosted sweep delivery (ai-doc/11 §7.2, the top rung of the ladder)

Upload this folder's `index.html` plus the canonical sweep wav to any host
that serves files VERBATIM — your own domain, GitHub Pages, any static host.
**Never an audio-sharing platform**: SoundCloud-class hosts transcode to
lossy and normalise loudness, which shaves the top octave the cliff
measurement depends on.

The wav is generated, not committed (it is 4.6 MB of pure determinism):

```bash
cd ../../prototypes && .venv/bin/python calibration_sweep.py && cp out/calibration-sweep-48k.wav ../hosting/calibration/
```

Then point the plugin's QR at the hosted page — no rebuild:

```bash
echo "https://your.host/calibration/" > "$HOME/Library/Application Support/Verse/calibration-hosted-url.txt"
```

With that file present the setup sheet's QR encodes the hosted page (any
internet on the phone works — isolated hotel/ship networks included) and the
local server stays up as the offline fallback, its URL printed small.
Delete the file to return to local-server-first.
