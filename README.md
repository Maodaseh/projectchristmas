# Dear December

A Christmas letter and optional keepsakes for friends who are far apart. Open index.html in a recent browser or serve the directory on an HTTPS static host. The app is self-contained, with no build, AI service, account or tracking required. Drafts live in memory until the tab is closed or reloaded.

## Writing a gift

1. Choose **Create a letter**, enter two names or nicknames, then pick **Guide me** for prompts or **Write my own** for blank stationery.
2. Edit the draft. In guided mode you can switch off the separate memory, appreciation, award and P.S. cards. Check the letter itself too, since it may mention the same details.
3. In **Add a personal touch**, open any tile and choose **Add to gift**. Only added tiles are shared. Removing one keeps it in your local draft only. Edits to an added tile update the draft immediately. **Send just the letter** strips all extras and the separate cards.
4. Preview the envelope, letter and extras. **Wrap my gift** prepares the delivery options. Nothing is shared automatically.

## Personal touches

| Choice | What happens |
| --- | --- |
| Memory slideshow | Add up to six JPEG, PNG or WebP photos, reorder them and write captions. The recipient can swipe or start the slideshow. The MP3 soundtrack is optional and starts only by choice. |
| Voice message | Record a short greeting or choose an audio file. Allow microphone access only when prompted after pressing Record. Review, replace or delete the clip. |
| A virtual hug | Hold or tap the hearts for an animated hug with a personal note. Send a hug back by sharing a reaction. |
| Two places | A decorative path connects two place names or nicknames. No location request or mapping service is used. |
| Two candles | Light the first candle. Your friend can light the second and include both in a postcard. |
| Open when… | Four optional envelopes for missing a friend, a hard day, laughter or celebration. Only filled envelopes appear. |
| Christmas countdown | A note appears at midnight on December 25 of the selected year in the recipient’s device time zone. The countdown is decorative. The note is already in the gift data. |
| Wishing star | Add a shared wish and invite your friend to contribute one. They must explicitly include both on a postcard. |
| Our scrapbook | Read the letter, pictures and the recipient’s draft reply on a printable page. Printing or saving a PDF depends on the browser. |
| Quiet replies | Pick a ready-made reaction and share it without writing a message. |
| Christmas together | Choose a tradition and optional time. The invitation displays in the reader’s time zone. Calendar export creates a 30-minute event. Use your usual app for the call. |

## Receiving and replying

The recipient can skip to the letter, leave sound off and decide which activities to try. The private wish appears only in the finished gift flow. It is never recorded in a reply. Anyone with access to the finished gift can open it and enter their own wish.

The two screens do not sync live. Replies are new postcards that the reader previews and shares manually. They include the two names and selected response. Additional switches control the memory, original letter, candles and shared wishes. Neither audio nor photos are sent back. A quiet reaction contains only the reaction, names and stationery. No read receipts or automatic notifications are sent.

## Media and sharing

- Microphone recording requires browser support and permission. Use HTTPS or localhost for development. File selection is available if recording fails. Voice notes are converted locally to mono WAV, up to 45 seconds. Voice file input is limited to 2 MB.
- Each photo can be up to 12 MB and is re-encoded as JPEG with a maximum long side of 1320 pixels. Song files are MP3 up to 6 MB and can contain identifying metadata. Use only media you have permission to share.
- **Download gift** creates a self-contained, unencrypted HTML file. Open it in a browser. Some messaging and mail apps block HTML files or disable scripts in previews.
- On a hosted site, text-only gifts and postcards can be shared as links. The gift data follows #gift= in the URL. Compression is not encryption. Long links can be truncated by some apps. Keep the site at the same address to preserve old links.
- **Share via Firebase** is optional. Media gifts need either a downloaded file or this online option. Very large combined attachments may require removing a photo or shortening the song before uploading.
- Anyone with a copy of the link or file can read it. Save a copy before leaving the page.

## Optional cloud transport

The db constant in index.html identifies the configured Firebase Realtime Database path. Only **Encrypt and upload** sends gift data to that database. The app generates a random ID and a separate AES-GCM key for each upload. A hosted link or downloaded online pass carries the key. The database receives ciphertext under /dearDecember/v1/<random ID>. Opening an online gift fetches that single record. No automatic cleanup runs. The owner can remove the record using the ID immediately following v1. in the pass. Deletion cannot revoke copies already downloaded.

The current client uses unauthenticated PUT and GET for individual records. Restricted database rules may deny these requests. Do not open a shared database to the public to enable uploads. Prefer an isolated project with authenticated and rate-limited publishing before enabling this at scale. Never put administrator credentials in the site. See [Firebase rule inheritance](https://firebase.google.com/docs/database/security/core-syntax).

Cloud tests use intercepted requests and simulated responses. Live write permissions are unverified.
