If a file sends in one community and stops in another, read the notice next to the composer. A service limit, an image limit, and a connection problem have different fixes.

## Attach a file

1. Open the channel or direct message that should receive the file.
2. Select **Attach file** beside the composer.
3. Check the name in the attachment preview. Remove anything you selected by mistake.
4. Add a message if you want one.
5. Send the message. Check the attachment or its status in the conversation.

Desktop encrypts the file on your device. On a service that supports chunked uploads, it can send a large file in parts. The recipient needs access to the conversation and the encryption key to read the file.

| What the notice says | What to change |
| --- | --- |
| The file is empty | Select a file with content. |
| Too many attachments | Send fewer files in one message. |
| The image exceeds the image limit | Resize or export a smaller image. Desktop needs to read the full image to remove location and camera metadata. |
| The service cannot accept the larger file | Choose a smaller file or ask the operator about support for chunked uploads. |
| Desktop cannot reach the service to check the limit | Wait for the connection to recover. Retry before changing your plan or re-encoding the file. |

A long Markdown attachment can exceed the inline preview limit. Use the download option when the app offers it.

## Before sending a photo or video

Desktop removes identifying metadata from supported image formats before encrypting a chat attachment. The treatment depends on the format. An unhandled type, including video, can keep its original metadata. A street sign or a name on a monitor stays visible in the picture. Crop or redact that part yourself before sending it.

A profile picture, community icon, or screenshot attached to a feedback report takes a different path. Those uploads must be readable by the service. For a sensitive image, check the destination as well as the pixels. See [how Concord handles photos](https://github.com/Concord-Voice/.github/blob/main/docs/architecture-behavior.md#what-happens-to-a-photo).

## Find or receive a GIF

Open **GIF** beside the composer to search the KLIPY catalog. Selecting a GIF sends it immediately to the open conversation. The provider search and the encrypted conversation are separate actions. The GIF provider processes the search needed to show the catalog.

Two privacy choices affect GIFs. **Load GIFs from KLIPY automatically** controls loading in chat. **Share GIF personalization with provider** controls personalization. Set each one to suit you in [Privacy](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Privacy#privacy-controls).

See the [upload notices](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Chat/AttachmentNotice.tsx), [file uploader](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/hooks/messaging/useFileUpload.ts), and [GIF picker](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/GifPicker/GifPicker.tsx).
