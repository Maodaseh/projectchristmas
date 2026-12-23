# Dear December

Open index.html in a recent Chrome, Edge, Safari or Firefox browser. No installation, API key, server or build is required.

## Make a gift

1. Choose Create a letter and answer the thirteen prompts. The second memory, friendship story, immediate message, award, plan and P.S. are optional.
2. Pick a tone and stationery. Edit the generated text and preview the entire gift. Changing an answer used by the generator can replace manual edits.
3. Choose Wrap my gift and download the HTML file before closing or refreshing. Drafts only live in the open tab.
4. Send the downloaded file to your friend. They can open it in a browser and print the letter to PDF. Some mail services block HTML attachments.

## Public links

For public sharing, publish the original index.html on an HTTPS static host. Open the hosted page to create a gift and copy its link. No backend is required. Keep the site at the same address so links continue working. Avoid sharing long links through services that truncate them.

For text-only gifts without Firebase, the gift lives in the URL fragment after #gift= or inside the downloaded file. Compression is not encryption. Anyone with the link or file can read the gift. There is no expiration or revocation. Do not publish downloaded gifts as your site.

## Customize

All styles, illustrations and logic are inline so downloaded gifts work offline. Edit steps for questions, generate for letter templates, reveal for the recipient scenes and sample for the demo. Keep the payload format compatible with previous links.

The bonus note appears only in the finished gift flow. Anyone opening a copy can make their own wish. No wish is stored in the gift, link or browser storage or sent to the author. This is not identity-based access control.

## Christmas together

In the editor, expand “Christmas together, miles apart” to choose a tradition, set an optional local date and time, and write an “Open when you miss me” note. The panel opens automatically for long-distance friends.

After the P.S., choose Christmas together and light the other window. This is a local illustration. The two browsers do not connect. The proposed time displays in each device’s time zone. Save to calendar creates a 30-minute calendar entry. Use your usual calling or messaging app for the activity.

Open the finished gift to send a postcard back. The recipient can add their side of the memory, choose a response and manually share the downloaded postcard or hosted link. The card includes both names, the shared memory, tradition, proposed time, reply and stationery. It omits the letter and private wish.


## A photo and a soundtrack

Expand Our photo & soundtrack in the letter editor. Choose one JPEG, WebP or PNG up to 12 MB and one MP3 song or recorded message up to 6 MB. Use files you have permission to share. Images are re-encoded as JPEG at up to 1280 pixels on the longest edge. Audio is included as supplied, including any embedded tags. Opening the envelope starts the audio. Use the header sound button to pause or resume. The return postcard omits both attachments.

Download gift creates a self-contained HTML file, including the attachments. This copy is readable by anyone with the file. Keep it as a backup. Attachments are too large for ordinary URL fragments.

## Optional Firebase transport

Share via Firebase uploads only after Encrypt and upload is pressed. The app encrypts the gift and media together with a fresh AES-GCM key. The database receives ciphertext under /dearDecember/v1/<random ID>. The hosted link fragment or downloaded online pass includes the decryption key. Treat it like the gift itself. Anyone with a copy can read it. Opening this version needs internet access. There is no automatic deletion. The database owner can remove the record by its random ID (the first field after v1. in the pass). A file saved offline will still work.

The db constant points to the specified Realtime Database. The app sends unauthenticated PUT and GET requests for individual gift records only. Locked rules will deny them. No database permissions were changed. Do not open your medicine app database to the public. A separate Firebase project with authenticated, rate-limited uploads is recommended before public launch. The current client has no sign-in or abuse controls. Never put admin credentials in this file. See https://firebase.google.com/docs/database/security/core-syntax for how parent permissions affect child paths.

Tests used intercepted requests with simulated Firebase responses. Live database permissions and network access remain unverified.
