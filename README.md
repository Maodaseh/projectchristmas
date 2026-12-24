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

## Downloading the gift as a PDF

Choose **Download PDF** in the editor or on the ready-to-send page. The recipient can do the same while reading the letter or on the final Christmas screen. This works in the current site and in newly downloaded HTML gifts. If a phone opens the PDF in its viewer, use the device’s share or save menu to keep a copy.

The browser formats the current letter locally on A4 pages using the selected stationery. The download is named “From [sender] to [recipient].pdf”. It includes the letter, P.S., enabled cards, personal messages, illustrated keepsakes, invitations, and captioned photos. The song and voice note are embedded files. Use the attachments panel of a compatible PDF reader to save them. Interactive controls stay in the website. A countdown message stays sealed until the selected Christmas, when you can download a fresh copy to include it. Private recipient wishes and unsent replies stay out. The PDF is an ordinary unencrypted document, so anyone with a copy can read it.

The exporter uses standard Times fonts for Western text. It draws lines with emoji or complex scripts using the device’s fonts, so appearance and text selection for those lines may vary across devices. The existing print controls remain available for printing and for saving the full scrapbook.

## Media and sharing

- Microphone recording requires browser support and permission. Use HTTPS or localhost for development. File selection is available if recording fails. Voice notes are converted locally to mono WAV, up to 45 seconds. Voice file input is limited to 2 MB.
- Each photo can be up to 12 MB and is re-encoded as JPEG with a maximum long side of 1320 pixels. Song files are MP3 up to 6 MB and can contain identifying metadata. Use only media you have permission to share.
- **Download gift** creates a self-contained, unencrypted HTML file. Open it in a browser. Some messaging and mail apps block HTML files or disable scripts in previews.
- **Create short link** saves an encrypted copy of the gift or postcard online. Tap **Copy link** or use your device’s share sheet. The 22-character code after # stays the same length regardless of the message or attachments. Treat a link like a copy of the gift. Anyone with it can read it.
- There is no character limit on answers, letters, notes or replies. The combined encrypted upload has a 15 MB transport budget. Very large gifts can be downloaded intact as an HTML file. An upload failure never shortens your writing.
- Old #gift= links and previously downloaded gifts still open. Open an old text link, expand **Shorten this link** below the envelope or postcard, then choose **Create short link**. Existing copies are unchanged.

## Optional cloud transport

Creating a link is the only action that uploads a gift. The browser generates a fresh random 128-bit AES-GCM key and a 96-bit IV for each encrypted copy. The fragment contains the URL-safe Base64 key. The first 18 bytes of its SHA-256 digest, encoded as URL-safe Base64, identify the Firebase record under /dearDecember/v1/. The IV and ciphertext are stored there. The app uses a create-only PUT and reads one record when the recipient opens the link. There is no automatic expiration. Removing a record does not revoke downloaded copies.

The current client uses unauthenticated requests for individual records. Prefer a dedicated project with authenticated, rate-limited publishing for public use. Never put administrator credentials in this file. See [Firebase rule inheritance](https://firebase.google.com/docs/database/security/core-syntax).
