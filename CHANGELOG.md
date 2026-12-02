# Changelog

## 0.5-dreamos24 (not released yet)
- Fix: crash (KeyError: 'config') when the settings were opened again and
  "Enigma2 playback system" (original/serviceapp) or the player for it was changed.
  On DreamOS the notifiers of a closed settings screen were not removed
  ("notifiers" there is a copy), now removeNotifier() is used.
- The installed version is shown in the plugin: in the title of the settings
  ("ServiceApp 0.5-dreamos24 - DreamOS port by Blacker91") and in the
  description in the plugin list.
- Update check: when the settings are opened (once per Enigma2 run), the
  first line shows the installed version and whether a newer ServiceApp is in
  the apt feed ("up to date" / "update available: ..."). Only a notice,
  nothing is installed; update with apt or the installer.

## 0.5-dreamos23
- Works with other exteplayer3 packages too: the package depends on
  exteplayer3-dreamos (>= 187-dreamos2) or any package named or providing
  `exteplayer3`, e.g. the Dreambox OS package of skyjet18
  (https://github.com/skyjet18/exteplayer3/releases) or an own build. Before,
  ServiceApp was removed together with exteplayer3-dreamos and could not be
  installed next to another exteplayer3 package without `--force-depends`.
  The options of ServiceApp need a recent exteplayer3 (187 or newer).
  No change in the plugin itself.

## 0.5-dreamos22
Needs exteplayer3 187 (exteplayer3-dreamos 187-dreamos2, installed with it;
on Dreambox One the new options need exteplayer3 187 or newer too).
- New options in both exteplayer3 sections: "DTS to AC3 5.1" and "TrueHD to
  AC3 5.1". The Dreambox has no DTS/TrueHD decoder, software decoding gives
  stereo PCM; with the option a soundbar or AV receiver gets 5.1 surround as
  AC3, which also passes through HDMI ARC of TVs that do not pass DTS.
- Audio track list shows the channels ("AC3 5.1", "AAC stereo"), and tracks
  decoded in software show their real codec ("DTS 5.1" instead of "AC3").
- Dual mono (two languages in one track, older TV recordings): the
  left/right/stereo choice in the audio menu works.
- The reason of a failed stream is in the log ("[ExtEplayer3] error ...");
  a live stream that answers 403/404 or no longer exists is not reconnected
  five times.
- New option "Report 5001/5002 as 4097 (picons)" (DreamOS): on (default, as
  before) reports 5001/5002 services to the skin as 4097, off keeps their
  real type, for picons named 5002_... (forum request).

## 0.5-dreamos19
- Picture resolution in the InfoBar also for live TS streams (e.g. Tvheadend):
  FFmpeg often starts them before it knows the picture size, so ServiceApp now
  also takes the size from exteplayer3's decoder events and, when still
  unknown, reads it from the decoder (/proc/stb/vmpeg/0) after the start.
- DTS software decoding is turned on once in both sections (ServiceMp3 4097
  and ServiceExtEplayer3 5002): installations from before 0.5-dreamos17 kept
  the old "off" value, so films with DTS (e.g. from EMC) had no sound. Turn it
  off again if you pass DTS to an AV receiver.

## 0.5-dreamos18
- Live streams (e.g. Tvheadend through ArchivCZSK) that end by themselves,
  because the server or proxy closed the connection, are reconnected instead
  of leaving a black screen (up to 5 attempts in a row, log
  "[ServiceApp] live stream ended, reconnect n/5"). Dream's InfoBar only does
  this for references flagged as live, which plugin bouquets are not.
  Videos with a known length end normally as before.

## 0.5-dreamos17
- Graphic subtitles (PGS from Blu-ray rips, DVB subtitles, XSUB) in the
  ServiceApp overlay. Needs exteplayer3-dreamos 184-dreamos3.
- Experimental package for Dreambox One / Two (DreamOS 2.6, enigma2 4.5.1r11,
  `_arm64`), not tested on a box yet. Built against the enigma2 4.3.3r3 headers
  changed to the 4.5.1r11 layout read from the One image (getLength64,
  eServiceReference, iSubtitleTrackInfo). No exteplayer3 for the One yet.

## 0.5-dreamos16
- A stream that cannot be opened (dead link, 403, ...) now shows Dream's
  "Service not found!" message instead of a black screen; live streams are
  reconnected by the InfoBar like with Dream's player.
- DTS software decoding is on by default on DreamOS (the Dreambox has no DTS
  decoder). Turn it off in the settings to pass DTS to an AV receiver.

## 0.5-dreamos15
- Picons in the infobar for 5001/5002 channels with every skin: the reference
  reported to skins (sServiceref) is 4097, like Dream's player, because skin
  picon code only maps 4097 stream references to satellite picon names.
- No more "listDir(http://...) - error" messages: no subtitle file search for streams.

## 0.5-dreamos14
- DreamOS playback events evPlay, evPause and evSeek, like Dream's servicemp3.
  PlexDream waits for evPlay: number key seeking, resume from the last
  position and the Plex timeline (watched status) now work with exteplayer3.
- PlexDream player: hold << / >> to skip by an entered number of minutes
  (added at start, the PlexDream files are not changed).

## 0.5-dreamos12
- "Play with ServiceApp": new choice "files only". Files from disk/NAS are
  played by ServiceApp (exteplayer3), streams stay with Dream's player.
- Settings: "MP3 software decoding" changed the DTS setting instead of MP3.
- From upstream ServiceApp (oe-mirrors, 2024-2026): exteplayer3 options are
  passed as separate arguments ("-a" "0" instead of "-a 0"), string options
  from the play URL (e.g. #sapp_ffmpeg_option=) are no longer ignored, new
  options -b and -5/-6/-7 (DASH CENC keys) and sapp_args, HLS master
  playlists: correct relative variant URLs and audio of separate renditions,
  getInfo(sServiceref) fix, translated section titles in the settings.

## 0.5-dreamos11
- Separate packages for mipsel and armhf, `serviceapp.so` is no longer
  moved by postinst.
- Needs exteplayer3-dreamos 183-dreamos9 (exteplayer3 and ffmpeg in one package).

## 0.5-dreamos10
- Setting "Play with ServiceApp": streams only, or streams and files (disk, NAS).
- Subtitles: "Delay" setting, 2.3 s by default (the DM520 decoder reports its
  position ahead of the picture), "Display time" keeps them longer on screen.

## 0.5-dreamos8
- Subtitles: black box behind the text (setting: black / semi-transparent / outline).
- No pause in live streams (and no timeshift message), pause stays for videos.

## 0.5-dreamos7
- Subtitles: shown by ServiceApp's own overlay (DreamOS has no text subtitle
  page). Embedded text tracks, external .srt, WebVTT from streams.
  Font size, colour and position in the settings.
- Saving the settings keeps the "all" mode of `serviceapp_replaceservicemp3`.

## 0.5-dreamos6
- Fix possible crash on enigma2 shutdown with servicemp3 replaced.
- "Play with ServiceGstPlayer" is only offered when gstplayer is installed.

## 0.5-dreamos5
- Plugin icon.

## 0.5-dreamos4
- Replacing servicemp3 (4097) works and is verified at startup (logged).
- Default: only URLs are played by ServiceApp, local files and recordings stay
  with Dream's player. Write `all` into `/etc/enigma2/serviceapp_replaceservicemp3`
  to take every 4097 service.
- Pause/seek in the InfoBar also for 4097 services played by ServiceApp.
- exteplayer3 is the default player for replaced servicemp3.

## 0.5-dreamos3
- EPG in the channel list and InfoBar for 5002 services.

## 0.5-dreamos2
- Split packages: ServiceApp, exteplayer3, ffmpeg.

## 0.5-dreamos1
- Port to DreamOS 2.5 (enigma2 4.3.3r3, Python 2.7).
- Pause/seek in the live-TV InfoBar for 5001/5002 services.
- One package for mipsel (DM520/DM525) and armhf (DM900/DM920).
