# ASCER Karaoke user guide

ASCER Karaoke helps you take requests, find a track and hand a playable MP4 to your DJ software. Start with setup, then do a practice request before your first show. The screenshots show a demo DJ and library on macOS. The same workspace tabs and steps apply on Windows.

## Download ASCER Karaoke 0.1.5 Preview

- [Windows x64 test installer](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/download/v0.1.5-windows-test/ASCER-Karaoke-0.1.5-Windows-x64-Setup.exe)
- [Mac with Apple Silicon](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/download/v0.1.5/ASCER-Karaoke-0.1.5-Apple-Silicon-Mac.zip)
- [Mac with Intel](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/download/v0.1.5/ASCER-Karaoke-0.1.5-Intel-Mac.zip)

[Windows test notes and checksum](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/tag/v0.1.5-windows-test) · [Mac release notes and checksums](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/tag/v0.1.5) · [All releases](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases)

[Add your local karaoke folder](#add-your-local-karaoke-folder) · [Install and connect libraries](#install-and-connect-libraries)

## Vocal options and creator setup

- When a singer chooses **Keep the original vocals**, use **Create from audio** on the original recording or select **Choose original audio**. The new MP4 keeps the original lead and backing vocals and adds highlighted lyrics.
- Instrumental requests can use versions already in the local library or online archive. A DJ can also convert the original recording into an instrumental.
- The ASCER microphone mark appears in the Mac app icon and desktop header. New videos can display the DJ credit while the singer’s name stays in the queue.
- For new local renders, choose **Local processing** under **Settings → Creator processing**. Then open **Create** and select **Download creator**. Allow about 15 GB free for download and extraction. Models are about 5.3 GiB, plus a platform runtime. You can choose a model folder and resume a paused download.

The screenshots and narrated walkthroughs below show **ASCER Karaoke 0.1.5** on macOS with a demo show and library. The demo QR code is for illustration. Use the QR code from your own **Request screen** when taking requests.

| Guide | Video walkthrough |
| --- | --- |
| [Install and connect libraries](#install-and-connect-libraries) | [Set up the app and library](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/videos/v0.1.5/ASCER-Karaoke-0.1.5-Setup-and-Libraries.mp4) |
| [Run a show](#run-a-show) | [Take a request and prepare an MP4](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/videos/v0.1.5/ASCER-Karaoke-0.1.5-Requests-and-Prepare.mp4) |
| [Create, share and reuse karaoke](#create-share-and-reuse-karaoke) | [Automatic sharing and DJ branding](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/videos/v0.1.5/ASCER-Karaoke-0.1.5-Sharing-and-Branding.mp4) |
| [Troubleshooting](#troubleshooting) | [Check your first upload](#check-your-first-upload) |

## Install and connect libraries

1. **macOS**. Download the Intel or Apple Silicon build from the links above. If you are unsure, look at **Apple menu → About This Mac**. Unzip the download and move **ASCER Karaoke** to **Applications**. End any active show and quit an earlier copy before opening this one.
2. **Windows x64**. Run the Windows Setup executable and open **ASCER Karaoke** from Start. The Windows preview installer is unsigned. See the [Windows test release](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/releases/tag/v0.1.5-windows-test) for the installer checksum.
3. On first launch with internet access, ASCER sets up the request page and shared catalogue access automatically. In **Requests**, look for **Request page ready**. To check access later, use **Settings → Shared karaoke library → Test connection**.
### Add your local karaoke folder

1. Connect the external drive or mount the network share if that's where your existing karaoke is stored.
2. Open **Settings → Karaoke folders → Add library folder** and choose the folder containing your karaoke. **Output folder** is where ASCER saves newly created karaoke and prepared copies.
3. Select **Scan all folders**. For MP3+G, keep the MP3 and CDG in the same folder with identical names before the extension.
4. Select a singer in **Requests** and look under **Available versions**. Drag a ready MP4 into your player, or use **Prepare MP4** to make a single video from a local ZIP or MP3+G pair.

![Karaoke folders and DJ library settings with the output and scan controls](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-library-settings.webp)

### Connect a DJ music library

Under **DJ music library**, pick your DJ software. Select **Use detected location** or **Choose file**, then select **Connect**. A readable library helps ASCER find the original audio you already own. Keep the drives containing that audio mounted.

| DJ software | Library ASCER reads |
| --- | --- |
| Rekordbox 6 and 7 | The live `master.db`, or a Rekordbox XML export |
| Serato DJ | `master.sqlite`, the legacy `database V2`, or a compatible M3U/M3U8 export |
| Engine DJ | `Engine Library/Database2/m.db` on the computer or mounted drive |
| Algoriddim djay Pro | `MediaLibrary.db` in the djay media library |

Save a newly added track in your DJ app before searching for it in ASCER. Streaming entries need a local audio file for conversion.

#### Live Rekordbox connector

For live `master.db` access, install the connector in the following location once. With XML, continue straight to **Choose file** and select your export. The connector reads the live collection. [pyrekordbox documentation](https://pyrekordbox.readthedocs.io/en/stable/quickstart.html)

**macOS** using Terminal with Python 3 installed

```sh
connector="$HOME/Library/Application Support/Ascer/Karaoke/rekordbox-connector"
python3 -m venv "$connector"
"$connector/bin/python" -m pip install 'pyrekordbox==0.4.4'
```

**Windows** using PowerShell with Python 3.11 and the Python launcher installed

```powershell
$connector = Join-Path $env:LOCALAPPDATA 'Ascer\Karaoke\rekordbox-connector'
py -3.11 -m venv $connector
& (Join-Path $connector 'Scripts\python.exe') -m pip install 'pyrekordbox==0.5.0'
```

Return to **Settings**, choose **Rekordbox**, then **Use detected location → Connect**. If you moved the collection, use **Choose file** and select your live `master.db`. For a connector installed elsewhere, set `ASCER_REKORDBOX_PYTHON` to the full path to its Python executable.

## Run a show

### Set up the QR screen

1. Open **Request screen**. Set your **DJ name**, audience heading and any social links. Select **Save settings**.
2. Choose **Open display window** for a live audience display, or **Save JPEG…** to use the 1920 × 1080 poster in your DJ software. **Open request window** previews the phone form.
3. Go to **Requests** and click **Start new show**. The same installation QR code can be used at later shows. Use **End show** to close submissions.

![Request screen with DJ settings beside the example QR poster](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-request-screen.webp)

Using VirtualDJ 8? [Show the QR poster between singers](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/wiki/VirtualDJ-8-QR-poster).

### Try a request

Scan your QR code on a phone. Enter **Your name**, **Song title** and **Artist**, then submit. The mobile number is optional. The confirmation says **You’re in the queue**. Use **Add singer** in ASCER to enter a request in person.

<img src="https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-singer-form.webp" width="300" alt="Example phone request form with name, song and artist fields">

### Prepare the version and hand it to your player

Select the singer. **Available versions** fills with matching local karaoke, online versions, and original audio from the connected DJ library. For a manual search, enter the title and artist and choose **Find versions**.

| Version | Action |
| --- | --- |
| Ready local MP4 | **Drag MP4** into a video-capable DJ deck or your collection. |
| Shared or archived karaoke, ZIP, or CDG and MP3 | Choose **Create MP4** for an online version or **Prepare MP4** for a local ZIP or MP3+G pair. Then use **Drag MP4**. |
| Original audio | Choose **Create from audio**. This uses an eligible shared master if available, or requires the compatible creator engine for a new render. |

![A selected singer and the matching versions in the queue](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-available-versions.webp)

Watch the row until **Drag MP4** appears. Then drag the track to Rekordbox or another compatible video player, and check the deck has loaded it. You can also paste a permitted source URL below the versions table and choose **Download**.

![Prepared karaoke version with the Drag MP4 action available](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-prepared-mp4.webp)

After a performance, select **Complete**. On macOS, the **Messages** action for a ready singer with a mobile number opens Messages and copies the ready-to-sing text for you to paste and send. Choose **End show** at the end of the night.

## Create, share and reuse karaoke

### Choose your DJ credit

Open **Request screen**, enter your **DJ name**, tick **Show DJ name on newly created videos**, and select **Save settings**. The credit appears in the lower-right corner on new exports and branded copies of shared ASCER masters.

### Make a new track

For online creation, choose **Settings → Creator processing → Online processing**. Then open **Create**, choose the original audio file and select **Create karaoke online**. The server processes the audio and the app saves the MP4 in your karaoke library.

Open **Create** and drop in a local audio file or select **Choose audio**. Choose **Lead vocals removed** for an instrumental karaoke export. Pick the resolution and select **Create karaoke locally**. You can also select **Create from audio** on an original-audio row in **Requests**.

On a fresh install, use **Download creator** to install the tools and models for local lyric timing and vocal removal. Once setup finishes, ASCER can create new MP4s locally. You can prepare shared or existing karaoke before installing the creator.

![Create workspace with an example audio track and the conversion controls](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/quick-start-create-karaoke.webp)

### What gets shared

- **Your local MP4** goes to the **Output folder** and uses your chosen DJ credit.
- **The shared master** carries ASCER Studio branding. ASCER keeps it in app data, submits it automatically when online, and removes that temporary file after the catalogue confirms the upload. A queued upload retries after the connection returns.
- **An existing shared master** is downloaded temporarily. ASCER adds your DJ credit and saves one MP4 to your output folder. It reuses the existing audio and lyric timing.

| Shared master | DJ’s local video |
| --- | --- |
| ![Demo karaoke frame with ASCER Studio branding](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/neutral-demo.webp) | ![Same demo karaoke frame with DJ Morgan credited at lower right](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/dj-branded-demo.webp) |

### Check your first upload

1. With **Show DJ name on newly created videos** enabled, create an instrumental version of a song that has no shared master yet. Check the MP4 in your selected output folder.
2. Look in **Settings → Shared karaoke library** for the pending count. The app syncs automatically. **Sync pending uploads** is available to retry from Settings.
3. Search for the same title and artist in **Requests**. Hover over the **Online** labels to check the source. Select **Create MP4** on the row whose tooltip says **Karaoke • Ascer Cloud**, or repeat the search from another ASCER installation. Open the prepared MP4 and check that the DJ name shown is the one saved on the installation that prepared it.

![Shared karaoke library Settings panel showing connection, upload status and sync controls](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/v0.1.5/shared-library.webp)

## Browse the library and use the other tools

- **Library**. Search by title and artist with **Find existing** when you are preparing tracks without a singer request. **Scan library** refreshes the indexed karaoke folders. Select a version and prepare it for your video player.
- **Bulk creation**. In **Create**, expand **Bulk creation**. Use **Add audio files** or **Add folder**, then **Start bulk creation**. ASCER processes one track at a time and reuses matching finished karaoke where available. **Stop after current work** stops the queue.
- **MP3 Downloader**. Paste a permitted audio source URL, choose a destination, and click **Download and convert to MP3**. This saves audio separately from the karaoke library. Use the download box in **Requests** when you want a karaoke video for a singer.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The QR form says requests are closed | In **Requests**, click **Start new show**. Use **Open request window** before putting the QR poster on a screen. |
| An existing local version is missing | Mount the source drive, add its folder in **Settings**, and select **Scan all folders**. Keep a CDG and its matching MP3 together. |
| ASCER finds the DJ database but an original track is missing | Check the track points to a readable local file. For Rekordbox, confirm the connector or use an XML export. |
| The result still says Create MP4 or Prepare MP4 | Select that action and wait for **Drag MP4**. Then drag the row into a video-capable player. |
| Create cannot start | Finish **Download creator** and select a readable local audio file. If a download stopped, choose **Download creator** again to resume. |
| Upload remains pending | Check the connection under **Shared karaoke library**. ASCER retries pending files when online. The service accepts eligible instrumental ASCER MP4 exports up to 90 MB and 15 minutes. |
| The DJ credit is missing | Save your name and enable the checkbox under **Request screen**. Prepare a shared ASCER master or create a new video to apply the credit. Existing local videos play with their original visuals. |
