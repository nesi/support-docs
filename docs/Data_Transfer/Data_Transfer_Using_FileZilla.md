---
created_at: 2026-12-16
description: How to set up FileZilla to copy files between your computer and Mahuika over SFTP, using the lander node as an SSH proxy.
tags:
    - file_transfer
title:  FileZilla
---

!!! prerequisite
    Have an [active account and project.](../Getting_Started/Getting_Started_Overview.md)

FileZilla is a free graphical client for copying files between your computer and Mahuika using SFTP.
You can use it on Windows, MacOS and Linux.
It is fine for everyday files. For large amounts of data, use [Globus](./Globus/Globus_Overview.md).

To reach Mahuika, FileZilla first connects to the lander node, then to the login node.
You will authenticate in your browser twice each time you connect: once for the lander node, and once for the login node.

## Install FileZilla

Download and install the **FileZilla Client** from the [FileZilla project website](https://filezilla-project.org/download.php?type=client).
The installer can offer to install other software as well. You do not need it, so decline any extra offers.

## Setting up FileZilla for Mahuika

### Set up the proxy

1. Click _Edit_ > _Settings..._.

    ![FileZilla Edit menu with Settings highlighted](../assets/images/Data_Transfer_FileZilla_1.png)

2. Under _Connection_, click _Generic proxy_ and set:

    - _Type of generic proxy:_ `SSH`
    - _Proxy host:_ `lander.hpc.nesi.org.nz`
    - _Proxy port:_ `22`
    - _Proxy user:_ your username

    Leave _Proxy password_ empty, and click _OK_.

    ![FileZilla Settings, Generic proxy page, with SSH selected and the lander host, port and user filled in](../assets/images/Data_Transfer_FileZilla_2.png)

!!! note
    FileZilla uses the generic proxy for every server you connect to.
    To connect to a server other than Mahuika, set _Type of generic proxy_ back to `None` first.

For more about the generic proxy settings, see [How to Use a Proxy Server](https://filezillapro.com/docs/v3/faq/proxy-server/) in the FileZilla Pro documentation.

### Add a Mahuika site

1. Click the _Site Manager_ button at the left of the toolbar.

    ![FileZilla toolbar with the Site Manager button highlighted](../assets/images/Data_Transfer_FileZilla_3.png)

2. Click _New site_, and name the site `Mahuika`.

    ![FileZilla Site Manager with the New site button and the new site named Mahuika highlighted](../assets/images/Data_Transfer_FileZilla_4.png)

3. On the _General_ tab, set:

    - _Protocol:_ `SFTP - SSH File Transfer Protocol`
    - _Host:_ `login.hpc.nesi.org.nz`
    - _Logon Type:_ `Interactive`
    - _User:_ your username

    Leave _Port_ empty, and click _OK_.

    ![FileZilla Site Manager General tab with SFTP, the login host, the Interactive logon type and the user filled in](../assets/images/Data_Transfer_FileZilla_5.png)

4. If FileZilla asks whether to remember passwords, choose _Do not save passwords_ and click _OK_.
   You log in to Mahuika in your browser, so there is no password for FileZilla to save.

    ![FileZilla Remember passwords dialog with Do not save passwords selected](../assets/images/Data_Transfer_FileZilla_6.png)

## Connect to Mahuika

1. Click the _Site Manager_ button, select `Mahuika`, and click _Connect_.

    ![FileZilla Site Manager with the Mahuika site selected and the Connect button highlighted](../assets/images/Data_Transfer_FileZilla_7.png)

2. The first time you connect, FileZilla will say that the host key of `lander.hpc.nesi.org.nz` is unknown.
   Tick _Always trust this host, add this key to the cache_ and click _OK_.

    ![FileZilla Unknown host key dialog for the lander host, with Always trust this host ticked](../assets/images/Data_Transfer_FileZilla_8.png)

3. FileZilla will show an _Authentication required_ dialog for `lander.hpc.nesi.org.nz`, with a link in the _Prompt_ field.
   Select the link, copy it, and open it in your browser.
   Authenticate in your browser as you do when you [log in with a terminal](../Getting_Started/Accessing_the_HPCs/Standard_Terminal_Setup.md).
   Then return to FileZilla, leave _Response_ empty, and click _OK_.

    ![FileZilla Authentication required dialog for the lander host, with the authentication link selected in the Prompt field](../assets/images/Data_Transfer_FileZilla_9.png)

4. The first time you connect, FileZilla will then say that the host key of `login.hpc.nesi.org.nz` is unknown.
   Tick _Always trust this host, add this key to the cache_ and click _OK_.

    ![FileZilla Unknown host key dialog for the login host, with Always trust this host ticked](../assets/images/Data_Transfer_FileZilla_10.png)

5. FileZilla will show a second _Authentication required_ dialog, this time for `login.hpc.nesi.org.nz`.
   Copy the new link, authenticate in your browser again, then return to FileZilla and click _OK_.

    ![FileZilla Authentication required dialog for the login host, with the authentication link selected in the Prompt field](../assets/images/Data_Transfer_FileZilla_11.png)

You are now connected to Mahuika.

## Transfer files

The left side of the FileZilla window shows the files on your computer, and the right side shows the files on Mahuika.

![FileZilla main window connected to Mahuika, with the files on your computer on the left, your home directory on Mahuika on the right, and the transfer queue at the bottom](../assets/images/Data_Transfer_FileZilla_12.png)

- To go to a directory on Mahuika, type its path in the _Remote site:_ box and press <kbd>Enter</kbd>, for example `/nesi/project/nesi99991` or `/nesi/nobackup/nesi99991`.
  Replace `nesi99991` with your project code.
- To upload, drag files or directories from the left side to the right side.
- To download, drag files or directories from the right side to the left side.

FileZilla lists transfers in the _Queued files_, _Failed transfers_ and _Successful transfers_ tabs at the bottom of the window.

!!! tip
    Copying many small files is slow. See [Avoid Transferring lots of Small Files](./Data_Transfer_Overview.md#avoid-transferring-lots-of-small-files) for how to bundle them into one file first.
