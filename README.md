# Tdarr Intel QSV HEVC/MKV Flow

[Deutsche Dokumentation](README.de.md)

Importable, native Tdarr Flow backups for an SDR media library. The project targets Plex, Emby and Jellyfin on Unraid with an Intel Xeon E-2146G / UHD P630 and Tdarr 2.85.01.

## Production Flow

Import [`tdarr-final-sdr-hevc-mkv-de-en-flow.json`](tdarr-final-sdr-hevc-mkv-de-en-flow.json) into Tdarr as the main flow.

### Processing rules

- **HDR and Dolby Vision:** never touched: no remuxing, stream cleanup or video encoding.
- **Resolution:** only SDR video at or below 1080p is eligible. Anything above 1080p stays unchanged.
- **Existing HEVC:** copied; non-MKV files are remuxed to MKV.
- **H.264:** below 1080p, or 1080p below 6 Mbps, is copied/remuxed; 1080p at 6 Mbps or above is encoded with Intel Quick Sync to HEVC Main10.
- **Video encoding:** QSV only, never CPU fallback; quality 20, `medium` preset, `-tune film -look_ahead 1`, 10-bit SDR output.
- **Container:** MKV.
- **Audio:** explicitly labelled German (`deu`, `ger`, `de`) and English (`eng`, `en`) tracks are retained. Explicitly labelled other languages are removed. Untagged audio is retained conservatively. German is ordered first and marked as the default when present.
- **Subtitles:** all subtitle streams are retained. A safe, text-only `mov_text` case becomes embedded SRT. Image subtitles (PGS/VobSub) are copied, never burned in. Mixed `mov_text` + image-subtitle sources are skipped unchanged to prevent unsafe conversion.
- **Cleanup:** data streams and embedded image/cover-art streams are removed.
- **Safety:** output duration must be 95–102% and output size 15–105% of the source. On validation failure Tdarr's native **Fail Flow** node retains the original and reports an error. On success the source is replaced.

## Other flows

- [`tdarr-qsv-sdr-test-flow.json`](tdarr-qsv-sdr-test-flow.json): earlier video/MKV test flow.
- [`tdarr-audio-de-en-default-flow.json`](tdarr-audio-de-en-default-flow.json): earlier standalone audio-policy test flow.

The final combined flow is the recommended one for normal operation.

## Requirements

- Unraid 7.3.1 or compatible
- Tdarr 2.85.01 or newer compatible version
- Intel iGPU exposed to the Tdarr node and a GPU worker with QSV selected
- A **mapped** Tdarr node for safe in-place replacement
- Native Community Flow plugins available, including `checkHdr` and `failFlow`

## Important operational notes

- Set Tdarr's library **Ignore terms in folder/filename path** to `.@__thumb` to exclude QNAP thumbnail cache files. Add other excluded series folders as comma-separated path fragments, for example `/Example Series (2020)/`.
- Do not configure Tdarr's legacy plugin stack for this library; this project uses Flows only.
- This repository deliberately excludes media and comparison samples. Keep backups until a representative rollout has completed.

## Tested behaviour

The flow has been tested with H.264 and HEVC sources, M4V/MP4/MKV remuxing, audio cleanup, `mov_text` to embedded SRT, PGS retention, HDR/Dolby Vision skipping, failed-output protection and successful in-place replacement. QSV quality 20 was selected after a Q20/Q21 comparison; Q20 provided a small measurable quality advantage at the cost of a moderately larger output.

## License / use

Use at your own risk. Test on copies first, keep backups, and inspect Tdarr reports after changes or Tdarr upgrades.
