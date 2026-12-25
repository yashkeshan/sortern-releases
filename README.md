# Sortern for Mac

Sortern helps you file Apple Mail messages into folders you describe in plain English. An airline receipt and a sale announcement can come from the same sender and still belong in different folders. Sortern runs its classification on your Mac and lets you review suggestions before moving mail.

**[Download the latest release](https://github.com/yashkeshan/sortern-releases/releases/latest)** · [Setup guide](https://www.yashkeshan.com/products/sortern/guide) · [Product overview](https://www.yashkeshan.com/products/sortern)

This repository distributes notarized Mac builds. The source code is at [yashkeshan/sortern-app](https://github.com/yashkeshan/sortern-app).

## Install and try it

You need an Apple silicon Mac running macOS 27 and Apple Mail.

1. Download the DMG attached to the release. The automatically generated source archives do not contain the app.
2. Open the DMG and drag Sortern into Applications.
3. Follow the setup guide. Try one familiar folder first, review the proposed moves and approve the ones that fit. You can undo a move later.

## Verify a download

From the folder containing your download, replace the example filename below with the exact filename you downloaded.

```sh
shasum -a 256 "Sortern-1.0.dmg"
```

Compare the full result with the SHA-256 checksum in the notes for that version. If the values differ, stop before installing.

## Share feedback

Use the Support link on the [Sortern product page](https://www.yashkeshan.com/products/sortern). Include your macOS and Sortern versions, the steps you took and the result you expected. For a sorting issue, a fictional sender, subject line and folder description are enough. Keep real messages and account details private.

## License

Sortern's source code is open under the [Apache License 2.0](LICENSE), at
[yashkeshan/sortern-app](https://github.com/yashkeshan/sortern-app). The name and icon are not
covered. Using the app is also subject to the [terms](https://www.yashkeshan.com/products/sortern/terms).
