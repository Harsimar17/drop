# Drop — send any file device to device

**Try it: https://harsimar17.github.io/drop/**

A single web page that sends photos and videos straight between devices (laptop ↔ iPhone ↔ anyone),
over any Wi-Fi or mobile data. Files travel directly between the two devices over an encrypted
WebRTC connection; they are never uploaded to a server. No laptop or server needs to stay running.

## Put it online with GitHub Pages (free, ~2 minutes, no coding)

1. Sign in at https://github.com and click **New repository** (top-right **+** → *New repository*).
   Name it e.g. `drop`, keep it **Public**, click **Create repository**.
2. On the new repo page click **uploading an existing file**, drag in `index.html` from this folder,
   then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* pick **Deploy from a branch**,
   branch **main**, folder **/ (root)**, then **Save**.
4. Wait about a minute and refresh. Your site is at `https://<your-username>.github.io/drop/`.

## How to use

1. Open the site on one device and tap **Create a room**. You get a 6-letter code and a QR code.
2. On the other device, scan the QR code, open the copied link, or type the code under **Join**.
3. Choose **Everyone** or one person under *Send to*, then tap **Choose files**. Any file type works:
   photos, videos, PDFs, documents, music, ZIPs, anything.
4. The receiver taps **Save all** (or ticks some files and taps **Save selected**), then picks how, once:
   - **Save to Photos / Files** (phones): one tap saves them all through the share sheet.
   - **Download as one ZIP:** a single download with everything inside.
   - **Download one by one:** each file downloads separately, with no extra clicks on a laptop.

## Good to know

- Both people must have the page **open at the same time** while sending.
- Received files live in the page's memory until you save them. Closing the tab clears them.
- Very large batches (several GB) may be too much for a phone's memory. Send them in smaller groups.
- Uses the free PeerJS service to introduce devices to each other. It only sees connection info, never your files.
