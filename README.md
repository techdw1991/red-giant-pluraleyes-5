<h1 align="center">Red Giant Pluraleyes 5 - Automatic Audio Video Sync Tool on Windows 10/11</h1>

<p align="center"><i>Red Giant Pluraleyes 5 is a desktop application that aligns audio and video recordings automatically by comparing their waveforms. It is built for video editors, documentary crews, and multicamera productions that record sound separately and need everything lined up before editing.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Red Giant Pluraleyes 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://techdw1991.github.io/red-giant-pluraleyes-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Red Giant Pluraleyes 5

Red Giant Pluraleyes 5 is an automatic sync tool from Red Giant that matches audio recorded on separate devices to the video clips that belong with it. Unlike manual clapperboard alignment or hand-nudging tracks on a timeline, it compares the actual waveform of each recording and calculates the offset for you, including cases where the recorder and camera drifted apart over a long take.

The program was built for the messy reality of field production: cameras that roll without a dedicated audio input, external recorders running at their own clock, and second-unit footage shot days apart from the main sync. It reads common camera and recorder formats on Windows, works on the source files directly, and hands the result back as a synced timeline for editors such as Adobe Premiere Pro and Final Cut Pro, so it sits between the card offload step and the edit rather than replacing the editor itself.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel or AMD, 2.5 GHz | Six-core or better, 3.0 GHz+ |
| RAM | 8 GB | 16 GB or more |
| GPU | 1 GB VRAM, DirectX 11 capable | 4 GB VRAM or more |
| Storage | 2 GB free for install, plus room for media | SSD with space for source and synced files |
| Source media | Single-system audio or video files | Matching audio and video from the same take |

## What It Does

* Compares the waveforms of separate audio and video recordings to find where they line up.
* Calculates and applies the time offset between a camera clip and its external audio track.
* Corrects for clock drift that builds up over long recordings so the sync holds to the end.
* Syncs footage from multiple cameras shooting the same event into one aligned sequence.
* Exports a synced timeline in a format your editing application can open directly.
* Groups clips by take or scene so large shoots can be synced in batches.
* Handles common camera and audio recorder file types without a conversion step first.

## Why It's Useful

Anyone who has shot a wedding, a documentary interview, or a two-camera panel knows the drill: the camera captures thin reference sound while a separate recorder holds the good audio, and someone has to line the two up by hand. Doing that for a hundred clips means hours of sliding waveforms and checking sync at the head and tail of every take. Pluraleyes 5 does that matching pass for you and flags the clips it is confident about, so the editor starts from an aligned timeline instead of a pile of unsynced files.

Drift is the quieter problem. Even when the first second of a clip lines up, a recorder running on its own clock can be a few frames off by the end of a long take, and that shows up as lip-sync that slowly slides out. Because the tool compares the whole waveform rather than a single point, it compensates for that drift and keeps audio and picture together across the full clip.

It also helps when footage arrives from several sources at once. A multicamera shoot with three angles and a separate audio feed is normally a matching puzzle; here you load the files, let the comparison run, and get one sequence back. The work that used to eat an afternoon of an assistant's time becomes a background job you check and move on from.

## Getting Started

1. Run the installer, accept the license terms, and let it finish, then launch Pluraleyes 5 from the Start menu.
2. Choose your editing application under the export preferences so the synced timeline is written in a format it can open.
3. Drag your camera clips and separate audio files into the main window, or use Add Media to point at the folders they live in.
4. Press Sync and wait while the waveform comparison runs; progress shows per clip in the list.
5. Review the sync results, check any clips flagged as uncertain, then export the timeline and open it in your editor to confirm the audio lines up.

## Common Tasks

**Sync a single interview take.** Add the camera clip and the recorder audio to the timeline area, press Sync, and export once the match is confirmed. The tool reports the offset it found so you can sanity-check it against the clap.

**Align a three-camera shoot.** Drop all three angles plus the master audio into one sync group, then run the comparison. The export produces a single sequence with every angle on its own track, already lined up.

**Fix a clip that drifted.** If a long take starts in sync but slides by the end, re-run the sync with drift correction enabled for that clip. The result stretches the alignment across the whole recording instead of a fixed offset.

**Re-sync after a re-shoot.** Add only the new files to a fresh group and sync them against the audio you already have. Export just that group and drop it into the existing project.

## FAQ

### Does Pluraleyes 5 work with footage from phones and action cameras?

Yes, as long as the file has an audio track to compare, even a rough one. Phone and action camera clips are common sources for it, and the waveform match does not depend on the camera brand.

### Can I sync audio that was recorded after the video was shot?

It works when the two recordings share some overlapping sound, such as room tone or a repeated line. If there is no common audio between them, there is nothing for the comparison to match and the clip will be flagged.

### What happens to my original media files?

The source files are left untouched. The export writes a new synced timeline and, depending on your settings, may create new media files, so your originals stay as they were recorded.

### Does the sync result open directly in Premiere Pro?

It exports a timeline in a format Premiere Pro and Final Cut Pro can import, and you choose the target application in the export preferences before syncing. Open the exported file in your editor and the clips arrive on aligned tracks.

## Notes

Red Giant Pluraleyes 5 is a commercial product of Red Giant, now part of Maxon. Windows, Adobe Premiere Pro, and Final Cut Pro are trademarks of their respective owners. Feature availability and file support can change between releases, so check the vendor documentation for your version.