# Live integration guide

Connect a live stream page and turn audience interactions into pet actions and effects.

> **Where to find it**: right-click the pet → Quick Settings → Live

[中文版 →](tutorial-live.md)

[← Back to download page](../README.en.md) · Website page: https://pet.stormyz.cn/live-guide

## Before you start

- Live interaction starts **off on every launch**; enable it in Quick Settings → Live and check its state there
- While enabled, the main pet **pauses desktop typing feedback**; enable automatic music triggers and stage display separately in Live settings if you want them
- Turning it off restores everyday desktop interaction

**Kick and Facebook require a signed-in Live license.** Events from those two platforms are relayed through our server, so they only work for accounts signed in on the desktop app with an active Live license. Without a session, or after the Live license expires, pairing is refused server-side — there is no anonymous relay. After expiry the app falls back to the one-time edition: the desktop pet keeps working and only live integration and camera face tracking switch off.

## Step 1: install the browser helper

The extension observes **newly displayed, visible interactions** on the paired live tab and forwards supported events to the pet on this computer. Earlier messages are never replayed. A green icon confirms the connection, not that every event type is supported.

1. Download the extension archive (offered on the website live page) and extract it
2. In Chrome or Edge extension settings, turn on Developer mode and load the unpacked `live-browser` folder
3. Open the pet's Quick Settings → Live, choose a platform, enable the interactions you need, apply, then click Browser Assist
4. Open the stream, expand its latest chat, enter the pet's pairing code in the extension and connect to the current live room
5. Keep the tab open and compare one new interaction against the received count, the floating text and the pet's reaction

After replacing the extension files you must **reload the extension and pair again**, otherwise the old version keeps running. Pin the extension to the toolbar so you can check the connection and re-pair easily.

## Supported platforms

Browser support depends on visible page layouts and access. Official API and relay paths have their own permissions and scope.

| Platform | What the browser can read |
| --- | --- |
| **Bilibili** | Visible chat, matched named joins and gift rows; quantities only when explicitly shown |
| **Douyin** | Matched chat, image emotes, named joins, follows, gifts, likes and shares |
| **Kuaishou** | Text and image emotes, with matched independent join, follow and gift notices |
| **TikTok LIVE** | Text and image emotes, with matched named joins, follows, gifts, likes and shares |
| **Facebook Live** | Browser text and image emotes; authorized Page access can also read comments |
| **Instagram Live** | Host comment dialogs or viewer-page comments, with attempted independent notices |
| **YouTube Live** | Live text, emotes and channel `/live` pairing; independent Super Chat, Super Sticker and virtual-gift notices |
| **Twitch** | Browser text, emotes and subscription notices; the official EventSub relay adds new subscriptions, resubscription messages, gifted subs, Bits and follows |
| **Kick** | Browser text and image emotes; the authorized webhook maps follows, new and renewed subscriptions, gifted subscriptions and KICKs |

The date and result of each platform's most recent live verification is recorded on the website live page: https://pet.stormyz.cn/live-guide

## Bind chat keywords to specific actions

Once events are flowing you can connect a keyword to a move — for example, play a specific action whenever a certain word shows up in chat. That part lives in the workshop:

- **2D pets**: open the Events tab, create an event, set the trigger to Live comment, fill in the comment keyword, then tick the action / effect / bubble under Then run
- **3D pets**: open the Actions and comments page, select an animation clip, enter the keyword and press Bind comment keyword

## Troubleshooting

Check these five in order: **platform selected correctly → live switch on → browser tab still open → extension version current → pairing code still connected**.

- Only newly displayed, matching notices are read; page redesigns, cooldowns and queues can all affect results
- Join banners without a reliable event ID are conservatively deduplicated, so a same-name re-entry may be ignored
- Image emotes keep their image labels; unlabeled images appear as `[表情]`. Canvas or background-only emotes are not guaranteed
- Unknown-event collection is optional and off by default

Client and extension versions must match: extension 2.12.x pairs with client 0.4.19 and later. If events thin out after a client update, check whether the extension needs updating too.

---

Download the client: https://github.com/firstleave/nuonuo-mochi/releases/latest
