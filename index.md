---
title: DriveAtlas Support
permalink: /
lang: en
---

# DriveAtlas Support

[Privacy policy](https://thienanblog.github.io/driveatlas/privacy/) · [Tiếng Việt](https://thienanblog.github.io/driveatlas/vi/)

DriveAtlas keeps a catalog of your external drives, so you can search them without plugging them in, and connects your network drives.

Questions, problems or ideas: [anvutech@gmail.com](mailto:anvutech@gmail.com). Please say which version of macOS you use. Never send a password.

## How do I add a drive?

Plug it in. It appears in DriveAtlas under “Connected, not in the catalog”. Select it and click “Allow Access and Scan…”. A window opens with the drive already chosen: click “Allow Access” there, without choosing a folder.

## Which drives work?

Every external drive that Finder shows: APFS, Mac OS Extended (HFS+), exFAT, FAT32 and NTFS. For Linux drives with ext2, ext3 or ext4, macOS needs a separate app by another developer, such as ExtendFS. Btrfs, XFS and ZFS are not supported.

## Does DriveAtlas change anything on my drives?

No. It only reads the names, sizes and dates of your files. It cannot write to NTFS drives either.

## Why can I not open a file I found?

The catalog holds the list of files, not the files. Plug in the drive, then choose “Show in Finder”.

## Files I added are missing

DriveAtlas scans a drive again when you plug it in. You can also select the drive and click “Rescan”.

## How do I connect a shared folder from Windows or a NAS?

Choose File > Connect Network Drive… and paste the address the way Windows shows it, for example `\\OFFICE-PC\Documents`. Sign in with an account of the computer that shares the folder. For a Windows PC, that is the password of the Windows account, not the PIN.

macOS asks whether DriveAtlas may find devices on your local network. Click “Allow”. If you clicked “Don’t Allow”, turn on DriveAtlas in System Settings > Privacy & Security > Local Network.

## Can I search my network drives too?

Yes. Select the network drive and click “Catalog This Network Drive”. DriveAtlas lists its files once, and after that you can search them even when the network drive is not connected. macOS asks whether DriveAtlas may access files on a network volume: click “Allow”. If you clicked “Don’t Allow”, turn on “Network Volumes” for DriveAtlas in System Settings > Privacy & Security > Files & Folders.

DriveAtlas does not read a network drive again by itself, because that can take long. Click “Rescan” when you want to update the list. If the connection ends during a scan, the last complete list stays.

If you change the address of a network drive, its list and its tags stay as long as the name of the shared folder stays the same. With another shared folder they are removed.

A folder shared by the same Mac cannot be cataloged as a network drive.

## What does the free version hold?

2 drives and 1 network drive. Cataloging the files of your network drive does not count as a drive. If you remove one, you can add another. A single purchase removes the limits. It is not a subscription.

## I bought the unlock. How do I get it on my other Mac?

Sign in to the App Store there with the same Apple Account, open DriveAtlas > Settings and click “Restore Purchases”.

## How do I get a refund?

Apple handles payments and refunds: <https://reportaproblem.apple.com>. After a refund everything you added stays in DriveAtlas. What is beyond the free limit stays searchable but is not scanned again. Network drives go on connecting.
