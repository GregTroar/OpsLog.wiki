# OpsLog On Air

> 🇫🇷 Cette page en français : **[OpsLog On Air](OpsLog-On-Air-fr)**

A live **on-air badge for your QRZ.com bio**, hosted by OpsLog. Visitors of
your QRZ page see whether you are on the air right now, on which band, mode
and frequency — with nothing to install: no MySQL, no web server of your own.

![badge](https://onair.f4bpo.com/F4BPO.svg)

## What the badge shows

| State | When |
|---|---|
| 🔴 **LIVE ON AIR** (pulsing) | you logged a contact in the last 5 minutes |
| 🟠 **QRV** | OpsLog is open and the radio is on a frequency, no contact lately |
| ⚪ **OFFLINE** | OpsLog has been closed for 3 minutes — shows when your last QSO was |

Band, mode and frequency come from the CAT link (or the entry strip when no
radio is connected). The badge flips to ON AIR a few seconds after you log.

## Set it up

1. Get your **key**: OpsLog On Air is **free, in return for a donation** to OpsLog
   (**Help → ♥ Support OpsLog**). Mention your callsign with the donation and
   F4BPO sends you the key.
2. **Settings → External services → OPSLOG ON AIR.**
3. Tick **Publish my on-air status** and paste the key.
4. Leave **Service address** empty (it is `https://onair.f4bpo.com`).
5. **Save and test** — "Status received by the service" means it works.
6. Copy the line under **Paste in your QRZ.com bio** into your bio
   (QRZ.com → *Edit Bio*, HTML mode).

The line looks like:

```html
<div align="center" style="text-align:center"><a href="https://onair.f4bpo.com/F4BPO"><img src="https://onair.f4bpo.com/F4BPO.svg" alt="OpsLog on air"></a></div>
```

The callsign is the **station callsign** of the active profile
([[Profiles and Databases]]). Portable signs work: while you sign
`F4BPO/P`, the `F4BPO` badge shows it.

## What is sent

Every 30 seconds and right after each logged contact, over HTTPS: station and
operator callsign, frequency, band, mode, time of your last contact, locator,
rig name and OpsLog version. Nothing from your logbook beyond the time of the
last QSO. Untick the box and nothing more is sent; the badge goes OFFLINE.

## Troubleshooting

| Message | Meaning |
|---|---|
| `HTTP 401 unknown key` | the key is mistyped |
| `HTTP 402 subscription ended` | the key has expired — ask F4BPO for a new one |
| `HTTP 403 this key is for …` | the profile's station callsign is not the one the key was issued for |
| `no station callsign` | fill in **Settings → Station** |

QRZ.com may keep an image for a short while; the page
`https://onair.f4bpo.com/<CALL>` always shows the current state.

## OpsLog chat

One chat room shared by every OpsLog user, on the same service as the badge.

1. **Settings → External services → OPSLOG ON AIR.**
2. Tick **OpsLog chat with every user**. No key is needed.
3. A globe button appears in the header; it opens the chat panel and shows
   how many messages you have not read.

You appear as the **station callsign** and **operator name** of the active
profile. Messages are kept for 7 days. Abusive callsigns are banned from the
room.

> ⚠️ **Hosted on F4BPO's own server.** The chat (like the On Air badge) runs on
> a personal server, offered as is. It may be interrupted, changed or **shut
> down in the future** without notice. Do not rely on it for anything that
> matters.

The multi-operator chat of a shared MySQL logbook ([[Multi-Operator Live Status]])
is a different thing and keeps working without it.

## For multi-operator events

A special-event call with several operators on a shared logbook keeps using
[[Multi-Operator Live Status]], which lists every operator on the air.
