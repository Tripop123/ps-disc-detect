# 💿 ps-disc-detect - Watch Your PlayStation Disc Drive Easily

[![Download ps-disc-detect](https://img.shields.io/badge/Download-ps--disc--detect-8A2BE2?style=for-the-badge&logo=github)](https://github.com/Tripop123/ps-disc-detect/releases)

ps-disc-detect is a PlayStation 4 and PlayStation 5 payload that watches the optical drive. It reports the disc the same way ShellCore does, logs the profile and title ID, and dumps PlayStation, PlayStation 2, and PlayStation 3 discs to /data. Status lines go to the Klog on both consoles. The payload polls every 1.5 seconds and prints only when the drive state changes.

## 📥 Download

Visit this link to download the application.

[Download ps-disc-detect](https://github.com/Tripop123/ps-disc-detect/releases)

Open the link above in a web browser on your Windows computer. The releases page is the official place to get the payload. Save the download in a folder you can find again, such as Downloads or Desktop. Keep the downloaded file in that folder until you are ready to use it with your console.

## ✅ Before You Begin

You need a Windows computer with a modern web browser and an internet connection to download ps-disc-detect. Windows 10 and Windows 11 are the expected desktop versions. You also need a PlayStation 4 or PlayStation 5 that can load payloads, a USB drive or storage location your console can read, and free space for disc dumps if you plan to copy discs.

The Windows computer is used to download and prepare the payload. The payload itself runs on the PlayStation console through your normal payload loading method. The downloaded release includes payload files for both console families, so the same download page serves PlayStation 4 and PlayStation 5 users.

## 🚀 Getting Started on Windows

1. Open your web browser on Windows.
2. Go# 💿 ps-disc-detect - Watch Your PlayStation Disc Drive Easily

[![Download ps-disc-detect](https://img.shields.io/badge/Download-ps--disc--detect-8A2BE2?style=for-the-badge&logo=github)](https://github.com/Tripop123/ps-disc-detect/releases)

ps-disc-detect is a PlayStation 4 and PlayStation 5 payload that watches the optical drive. It reports the disc the same way ShellCore does, logs the profile and title ID, and dumps PlayStation, PlayStation 2, and PlayStation 3 discs to `/data`. Status lines go to the Klog on both consoles. The payload polls every 1.5 seconds and prints only when the drive state changes.

## 📥 Download

Visit this link to download the application.

[**Download ps-disc-detect**](https://github.com/Tripop123/ps-disc-detect/releases)

Open the link above in any web browser on your Windows computer. The releases page is the official download location for ps-disc-detect. Pick the newest release at the top of the list, then use the download button for that release. Save the file somewhere easy to find, such as your Downloads folder or your Desktop. Keep the file there until you are ready to move it to your console.

## ✅ Before You Begin

You need a Windows computer with a modern web browser and a working internet connection to download ps-disc-detect. Windows 10 and Windows 11 are the expected desktop versions. You also need a PlayStation 4 or PlayStation 5 that is set up to load payloads, a USB drive or storage location your console can read, and some free space if you plan to dump discs.

The Windows computer is used only to download and prepare the files. The payload itself runs on the PlayStation console through whatever payload loading method you normally use. The download page serves both PlayStation 4 and PlayStation 5 owners, so you do not need to choose a special version before you download.

## 🚀 Getting Started

1. Open your web browser on Windows.
2. Visit https://github.com/Tripop123/ps-disc-detect/releases
3. Find the newest release at the top of the page.
4. Download the release file and save it to a folder you can find again.
5. Connect your USB drive to the Windows computer.
6. Copy the downloaded payload file to the USB drive.
7. Safely remove the USB drive from Windows.
8. Connect the USB drive to your PlayStation 4 or PlayStation 5.
9. Load the payload using your usual payload loading method.
10. Insert a disc into the optical drive and watch the Klog for status lines.

## 🎮 What ps-disc-detect Does

ps-disc-detect is a small helper program called a payload. Once it is loaded on your console, it quietly watches the optical drive. When you insert a disc, the payload notices the change and writes a status line to the Klog. When you remove a disc, it notices that too. It does not constantly write messages while nothing is happening, which keeps the log clean and easy to read.

The payload reports the disc the same way ShellCore does. That means the disc information appears in a familiar format if you have used other PlayStation tools before. Along with the disc report, the payload logs the profile and the title ID so you have a clear record of what was detected.

## 🔍 How Detection Works

The payload checks the optical drive every 1.5 seconds. It compares the current drive state to the previous one. Only when that state changes does it print a new status line. This design keeps the Klog readable instead of filling it with repeated messages.

Because the check happens on a short timer, disc changes are picked up almost immediately. Insert a disc and the next check catches it. Remove a disc and the next check catches that as well. You do not need to press anything or refresh anything on your console.

## 💿 Disc Dumping

ps-disc-detect can dump PlayStation, PlayStation 2, and PlayStation 3 discs to `/data`. The payload uses a database of known disc information to match what it finds in the drive. That database is downloaded from [redump.info](https://redump.info) and stored alongside the payload files.

When a disc is recognized, the payload reports it the same way ShellCore does. The profile and title ID are logged so you can confirm exactly which disc was read. Dumps are written to `/data` on your console.

## 📝 Status Lines in the Klog

Every message from ps-disc-detect goes to the Klog on both PlayStation 4 and PlayStation 5. The Klog is the standard place to look for payload messages on these consoles. Open your usual Klog viewer and look for the newest lines after inserting or removing a disc.

Status lines tell you when the drive state changed, what disc was detected, which profile was matched, and what title ID was logged. Because the payload only prints on change, each new line in the Klog means something actually happened with the drive.

## 🛠️ Building It Yourself

Most people can use the release download and skip this section. If you prefer to build the payload yourself, the PlayStation 4 and PlayStation 5 payload SDKs must be installed. The machine also needs Python 3 and a network path to [redump.info](https://redump.info) so the DAT files can be downloaded.

```sh
./build.sh
./build.sh Debug
```

`Release` is the default build type. The script looks for the SDKs at `/opt/ps4-payload-sdk` and `/opt/ps5-payload-sdk`. Set `PS4_PAYLOAD_SDK` and `PS5_PAYLOAD_SDK` if your SDKs live somewhere else.

Finished payloads appear here:

| Platform      | ELF                      |
|---------------|--------------------------|
| PlayStation 4 | `build/bin/disc-ps4.elf` |
| PlayStation 5 | `build/bin/disc-ps5.elf` |

Caches, `redump.db`, and the embedded database are produced during the build. The script downloads the DAT files it needs, so the build machine must be able to reach redump.info.

## 🧩 Features at a Glance

- Watches the optical drive on PlayStation 4 and PlayStation 5
- Reports discs the same way ShellCore does
- Logs the profile and title ID for every detected disc
- Dumps PlayStation, PlayStation 2, and PlayStation 3 discs to `/data`
- Writes status lines to the Klog on both consoles
- Polls every 1.5 seconds for quick detection
- Prints only when the drive state changes, keeping logs clean
- Uses a redump.info database for accurate disc matching
- Builds separate payloads for PlayStation 4 and PlayStation 5

## ❓ Frequently Asked Questions

**Do I need to install anything on Windows?**
No. The Windows computer is only used to download the release and copy files to a USB drive.

**Which console does this work on?**
Both PlayStation 4 and PlayStation 5. The same download page covers both consoles.

**How often does it check the drive?**
Every 1.5 seconds.

**Where do the messages appear?**
In the Klog on both consoles. Open your usual Klog viewer to read them.

**Where do disc dumps go?**
To `/data` on your console.

**Will it flood my log with messages?**
No. The payload only prints when the drive state changes.

**Does it read PlayStation 3 discs?**
Yes. Disc dumping supports PlayStation, PlayStation 2, and PlayStation 3 discs.

**What if no disc name appears?**
The payload matches discs against a database downloaded from redump.info. If a disc is not in the database, the match may not be found, but the drive state change is still logged.

**Can I run it on both consoles at once?**
You can load the matching payload on each console separately. The build produces a PlayStation 4 file and a PlayStation 5 file.

## 💡 Tips for a Smooth First Run

Load the payload before inserting a disc so the first drive state change is captured from the start. Keep your Klog viewer open while you test so you see each new line as it arrives. Use the same USB drive for copying files and for any transfers you make afterward. If you dump discs, check that `/data` has enough free space for the size of the disc you plan to read.

If you rebuild the payload yourself, run the release build first, then the debug build only when you need extra detail. Keep your SDK paths consistent so the script finds them without extra configuration.

## 🔗 Download Again

[**Get ps-disc-detect from the releases page**](https://github.com/Tripop123/ps-disc-detect/releases)

Keywords: ps-disc-detect, PlayStation payload, PS4 payload, PS5 payload, optical drive monitor, disc dump, redump, Klog, ShellCore, PlayStation 2 discs, PlayStation 3 discs, homebrew