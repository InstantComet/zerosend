# ZeroSend

Send and receive files with [LocalSend](https://localsend.org) on the M5Stack CardputerZero.

ZeroSend is an APPLaunch app that speaks the open LocalSend protocol (v2, HTTPS), so the free LocalSend app on Android, iOS, Windows, macOS and Linux sees the Cardputer as one more device. Nothing goes through the cloud.

- **Receive**: open ZeroSend and it appears in LocalSend under the Cardputer's name. Incoming files are shown with sender, names and sizes. Press Y to accept or N to decline, or set ZeroSend to accept everything. Files and folders are saved to `~/Downloads`. Text messages pop up on screen.
- **Send**: devices on the same Wi-Fi are found by multicast. Pick one and send files and folders (Space marks several) or a text message. `A` adds a device by IP address or name, for networks without multicast such as Tailscale.
- ZeroSend only runs while the app is open.

![home](screenshots/home.png) ![incoming](screenshots/incoming.png)
![transfer](screenshots/transfer.png) ![browser](screenshots/browser.png)

## Keys

The screen sits right over the number row, so ZeroSend works like [Gh0st OS](https://github.com/therezor/CardPuterZeroOS/blob/main/docs/design.md#the-action-bar): each action is a label at the bottom edge of the screen, right above the key that runs it.

| Key | Action |
|---|---|
| 4 | back / exit (same as Esc) |
| 5, 6, 7 | the actions labelled above them: Rescan and Add IP, Files / Text / Forget, Mark / Up / Send, Decline / Accept, Cancel, Save, Prev / Next |
| 8 (≡) | setup: name, ask first or accept all |
| F / X | move |
| Enter | send to the device / open a folder / send the file |
| Esc | back / exit |

Forget asks for a second press. While typing, the digits type and the bottom line shows key hints instead. The letter shortcuts still work: R rescan, A add IP (`100.x.y.z`, `host:port`), S setup, Space mark, Y send marked or accept, N decline.

## Install

From the CardputerZero AppStore, or on the device:

```sh
git clone https://github.com/InstantComet/zerosend && cd zerosend && sudo bash install.sh
```

Needs `python3-pil` and `python3-cryptography` (both on the stock image). The TLS certificate is generated on first start (`~/.config/zerosend/`). Its SHA-256 is the LocalSend fingerprint.

## Protocol notes

- Discovery: UDP multicast `224.0.0.167:53317`, answered with `POST /api/localsend/v2/register`.
- Server: `register`, `info`, `prepare-upload`, `upload`, `cancel`. A single `text/*` file with a `preview` is treated as a message (204).
- LocalSend 1.18+ requires a client certificate (mTLS) when sending to it. ZeroSend presents its own certificate.
- PIN-protected receivers and the browser download API are not supported.

## Testing without the LCD

```sh
python3 app/app.py --serve              # receive, log to stdout, accept everything
python3 app/app.py --send IP[:port] PATH|text:MESSAGE
python3 app/app.py --preview home out.png
```

Unofficial: ZeroSend is an independent implementation of the LocalSend protocol and is not affiliated with or endorsed by the LocalSend project.

License: MIT
