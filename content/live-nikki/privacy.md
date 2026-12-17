---
title: Live Nikki Privacy Policy
description: How Live Nikki accesses, uses, stores, and shares Google Drive data.
---

This policy applies to [Live Nikki](https://blog.ksmtang.com/live-nikki/), a personal workflow operated by Kasumi Tang to keep a diary of my own livestreams.

## What the workflow accesses and why

Live Nikki uses rclone and Google OAuth with the `drive.file` permission. It creates and manages the Google Drive folder and files used by this workflow, including selected still images from my recordings, filenames and time indexes. It uses that access to upload and check the diary files, not to scan my existing Drive or access Gmail. Full recordings are kept in local storage and are not uploaded by this workflow.

## Storage and sharing

Diary files are kept in my private Google Drive. The Google authorization token is stored in the local rclone configuration on the machine that performs uploads. Neither the token nor the diary files are published on this site. If I ask ChatGPT to summarize particular diary files, I make those selected files available through my connected Drive account for that purpose. Live Nikki does not sell the files or use them for advertising.

## Retention and controls

Uploaded files stay in Drive until I delete them. Deleting a Drive file does not delete the local recording. To stop future access, I can remove Live Nikki's access in [Google Account connections](https://myaccount.google.com/connections); revoking access does not delete files already uploaded. For questions about this workflow, use the support email shown on its Google OAuth consent screen.
