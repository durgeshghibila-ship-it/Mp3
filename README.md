HQ Audio Streamer
A high-fidelity web application to stream PC system audio directly to a mobile device over Wi-Fi.
This version is optimized for Music Quality, disabling standard noise suppression and echo cancellation to provide raw, clear audio.
Features
* High Quality Audio: Configured for stereo sound with no audio processing filters.
* Low Latency: Optimized constraints for real-time streaming.
* Privacy First: Uses WebRTC (PeerJS) for a direct Peer-to-Peer connection. No audio passes through a server.
* No Install: Runs entirely in the browser.
How to Deploy (GitHub Pages)
* Create a new Public Repository on GitHub.
* Upload index.html and this README.md file.
* Go to Settings > Pages.
* Under Build and deployment, set the Source to Deploy from a branch.
* Select main (or master) branch and click Save.
* Wait about 1 minute, and your site will be live at: https://yourusername.github.io/your-repo-name
How to Use
1. On the PC (Sender)
* Open the website link.
* Click I am the PC (Sender).
* Click Copy to copy your unique Stream ID.
* Click Start Broadcast.
* Crucial: When the screen sharing popup appears, select the Chrome Tab you want to stream (e.g., YouTube) and ensure the "Also share tab audio" box is checked.
2. On the Phone (Receiver)
* Open the website link.
* Click I am the Phone (Receiver).
* Paste the Stream ID from the PC into the box.
* Click Connect & Listen.
* Note: If audio does not start automatically, tap the screen once.
Troubleshooting
* No Audio? Refresh the PC page and make sure you check the "Share tab audio" box in the browser popup.
* Connection Failed? Ensure both devices have internet access. If using restrictive Wi-Fi (like a school or office), the P2P connection might be blocked.
