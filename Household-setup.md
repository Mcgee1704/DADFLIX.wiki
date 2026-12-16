# The first evening with DADFLIX

**Design proposal.** This page describes a future setup wizard. The [current demo](https://github.com/Mcgee1704/DADFLIX/wiki/Quickstart) plays a prepared family export. It does not create household accounts or protect the demo with a PIN.

## What you see on the TV

1. **Where do you keep your films?** Choose a personal computer or home server. Start the companion there and confirm a short-lived pairing code on both screens. Keep original recordings in a private folder on that machine.
2. **Who watches here?** Give each person a name and a picture. Choose adult or child. Keep Guest available for visitors.
3. **Who manages the library?** Select one or more adults. Two parents and a third caregiver could all manage profiles, devices and title permissions. Keep at least one administrator. Each administrator sets a personal PIN. A child cannot be an administrator.
4. **Who can switch profiles?** PIN protection starts enabled. An administrator may opt a specific household device into PIN-free switching. Show a warning that anyone using it could open the administrator profile and private films. Remember the last choice separately on each device. Leaving a child profile still requires an adult PIN. A new or unpaired device gets no exception.
5. **What can everyone watch?** Start with an empty child library. Review real frames and play the film before approving it for the family, selected viewers or particular devices. A private series restricts its seasons, episodes, previews and derived shorts.
6. **Try the result.** Show the library as a guest and as each child before finishing. Confirm the last successful sync and which films are available offline.

## Where the work happens

| Home setup | Editing and viewing |
|---|---|
| Personal computer and Android TV | The household chooses the footage and directs an AI assistant on the computer. The player can stream while the computer is on. A paired Android Debug Bridge (ADB) connection can transfer an approved catalog and its files to a dedicated TV drive. |
| Home server | The server stores approved versions and enforces profile permissions over the home network. An editor on the server or a separate authorized computer can prepare new versions. The TV can keep playing after the editing computer shuts down. |

The editor needs explicit permission for source folders and for any external processing. An administrator can manage the library without gaining access to another person's raw recordings. New edits start private. Each external publication needs separate approval from the channel owner.

## Coming back tomorrow

Open the last authorized profile, including Guest if it was explicitly chosen. Show up to five recent studio releases and remove finished films for that viewer. Hide the row when empty. Keep the films in the library. Use a single thumbnail height in Continue Watching, even when a vertical short is off screen.

When permissions change, refresh connected devices and show any outstanding offline copies. A disconnected TV keeps its last snapshot. An unencrypted drive can be read outside the app. A household that needs stronger separation should keep sensitive titles off that drive.

## Implementation boundary

The [policy examples](https://github.com/Mcgee1704/DADFLIX/tree/main/policy) currently model one administrator. A future service would need a set of administrators, protected enrollment and recovery, server-side session checks, device revocation and tests for the last administrator leaving. A client-supplied profile name must never unlock a private film.

[Privacy](https://github.com/Mcgee1704/DADFLIX/wiki/Privacy) · [Android TV](https://github.com/Mcgee1704/DADFLIX/wiki/Android-TV) · [Sharing](https://github.com/Mcgee1704/DADFLIX/wiki/Sharing)
