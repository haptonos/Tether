<p align="center">
  <img src="docs/img/tether-logo.png" width="72" height="72" alt="Tether logo">
</p>

<h1 align="center">Tether</h1>

<p align="center">
  <strong>Team chat that stays inside your network.</strong>
</p>

<p align="center">
  Channels, direct messages, threads, search and view-only screen sharing for Windows teams,
  hosted entirely on your own servers. People sign in with the Windows account they already have.
  Tether never connects to the internet.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/.NET-10-512BD4" alt=".NET 10">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Platform: Windows">
</p>

<p align="center">
  <a href="#why-tether">Why Tether</a> ·
  <a href="#messaging">Messaging</a> ·
  <a href="#roles">Roles</a> ·
  <a href="#security">Security</a> ·
  <a href="#operations">Operations</a> ·
  <a href="#resiliency">Resiliency</a> ·
  <a href="#screen-sharing">Screen share</a> ·
  <a href="#meetings">Meetings</a> ·
  <a href="#requirements">Requirements</a>
</p>

![The Tether desktop app in its dark theme: the release-4-2 channel open with a four-reply thread beside it, and a sidebar with Mentions & replies, Favorites, Channels and Direct messages.](docs/img/tether-channel-thread.webp)

<sub>All names in the screenshots are fictional placeholders. Any resemblance to real people is accidental. Select a screenshot to open it full size.</sub>

---

## Why Tether

Most team chat is a service on someone else's servers, and every message passes through it. Tether is software you run yourself. **It makes four promises.**

| | |
|---|---|
| **No cloud** | The desktop app, the server and the database all run on your own network. There is no fourth piece somewhere else. |
| **No internet connection** | Tether never contacts an outside server: no telemetry, no update check, no license server. |
| **No passwords** | People sign in with their Windows logon. The server runs as a managed account, so there is no password to store or rotate. |
| **One backup** | Every message and every attachment lives in one SQL Server database, so one backup covers everything. |

---

## Messaging

**The text half of team chat, done properly.** Tether covers the parts of a chat tool a team uses all day and leaves out the parts that need a media server or the internet.

| Feature | What it does |
|---|---|
| **Channels** | Public channels anyone can browse and join, and private channels that are invite-only. Anyone can create one. Each channel has its own admins, a topic and a purpose, and can be archived and brought back. Filter your list by public, private or archived, and pin favorite channels and people to the top. |
| **Direct messages** | One-to-one conversations, started from a channel or from the People tab. |
| **Threads** | Replies stay with the message they answer instead of filling the channel. A "Mentions & replies" list collects what needs your attention. |
| **Mentions and reactions** | Type `@` and pick a name to mention someone; they get a notification. A channel's admins can also type `@channel` or `@here` to flag a message for everyone in the channel. Anyone can add an emoji reaction to any message. |
| **Attachments** | Attach files to any message. They are stored in the database beside the message, so they are backed up and restored with it. |
| **Search** | Full-text search across every message you are allowed to read, plus attachment file names and the text inside Word, Excel, PowerPoint, text and CSV files. |
| **Edit and delete** | Fix a message or remove it. The edit history is kept on the server. |
| **Presence and status** | Online, Away and Offline, with how long someone has been away. Set a status note with an emoji and an expiry, such as "In the lab until 2". |
| **People** | A directory of everyone, filled from Active Directory with name, title, department and photo. Filter it, start a message, or add someone to a channel you run. |
| **Unreads and notifications** | Unread counts, a "new messages" divider where you left off, Windows toasts for mentions and direct messages, and per-channel mute. |
| **Works through a blip** | The Tether desktop app keeps a week of messages on your PC, so you can still scroll back if the connection to the server drops. When the connection returns, the app catches up on its own. |
| **A proper desktop app** | A native Windows application with light, dark and high-contrast themes, comfortable and compact density, and keyboard shortcuts for finding people, channels and messages. |

![Search results for "release notes", with the words marked in two messages and in the names of the Word files attached to them.](docs/img/tether-search.webp)

---

## Roles

**Four roles, and what each one can do.** Tether has no separate user accounts to manage. Who someone is comes from Active Directory, and what they can do comes from one of these roles.

| Role | What it can do |
|---|---|
| **Member** | Everyone with an enabled account in the directory. A member reads public channels and the private channels they belong to, posts, creates channels, and can present a screen share. |
| **Channel admin** | Whoever creates a channel, plus anyone they promote. A channel admin runs that one channel: its name and topic, who is in it, who else is an admin, and whether it is archived. They can remove a message in it and use `@channel`. |
| **Tether admin** | The members of one Active Directory group that you choose. A Tether admin can manage any channel, including one whose admins have all left, but cannot read a private channel without joining it, and joining is recorded. |
| **IT administrator** | Whoever runs the server. They install and upgrade Tether, change its settings, back it up and read the audit trail. This is a Windows and SQL Server responsibility, not an account inside Tether. |

![The Tether admin's All channels list: every public and private channel with its type, member count and channel admins, one of them flagged as having no admin.](docs/img/tether-admin-all-channels.webp)

---

## Security

**Being on the internal network earns no trust.** Tether is secure by default. Every connection is signed in and encrypted even though it never leaves your network, and **a setting left blank switches a capability off** instead of leaving it open. Leave the admin group unset, for example, and nobody is an admin.

| Area | How Tether handles it |
|---|---|
| **Identity** | Built for Active Directory. People sign in automatically with their Windows logon (Kerberos), and Tether reads names, titles, departments and photos from the directory over LDAP. Each person is keyed by their permanent Active Directory identifier, so a renamed account keeps its history. A disabled account is refused everywhere, and its open app is closed at the next directory sync. |
| **Desktop app to server** | HTTPS and secure WebSockets only, with a certificate from your own certificate authority. The desktop app refuses a plain-http server address. |
| **Server to database** | An encrypted connection, signed in as a Windows managed service account. No database password exists anywhere in Tether's settings. |
| **Server to directory** | Signed and encrypted LDAP as the same managed account, read once a night. The directory is never queried while someone is waiting on a request. |
| **One access rule** | Every read of a message, in a channel, a search or a sync, goes through the same authorization check. Search cannot return something the channel list would hide. |
| **Tether admins** | Tether admins can rename, archive and fix the membership of any channel without being able to read private ones. If a Tether admin adds themselves to a private channel, that is an ordinary audited event. |
| **Audit trail** | Membership changes, admin actions, sign-in sessions and screen shares are written to an audit table that the server's own account cannot alter or delete. Tether can also integrate with a syslog collector, streaming every audit record to it over mutually authenticated TLS. |
| **Retention** | Nothing is purged. Messages, edit history, attachments and audit records are all kept. When someone deletes a message it disappears from everyone's view, but its text stays in the database, where an auditor can still retrieve it along with who deleted it. |

---

## Operations

**Small enough for one administrator to run.** One Windows service and one database are all Tether needs. No message broker, no cache tier, no container platform, nothing extra to patch.

| Area | What you get |
|---|---|
| **Scripted install** | PowerShell scripts set up the managed service account, install the Windows service, apply database changes and verify the environment. Tether never changes the database structure on its own. |
| **Releases you can verify** | A release is one folder with a checksum for every file. The installer checks it and refuses a folder that doesn't match. Rolling back means installing the previous folder. |
| **Desktop app delivery** | The Tether desktop app is a signed MSIX package served from a file share, which also delivers updates. The server address comes from a machine setting you push by Group Policy. |
| **A real runbook** | Written for an IT administrator who did not build Tether: install, upgrade, rollback, backup and restore, certificate renewal, and what to check when something looks wrong. |
| **Monitoring integration** | Tether plugs into the monitoring you already run. Warnings and errors go to the Windows Event Log, where standard monitoring tools pick them up. Audit and sign-in records can stream to a syslog collector. A health address reports whether the database, the directory and the nightly sync are working, for any uptime monitor to poll. Day-by-day log files stay on the server, and no log ever contains message text, attachment contents or search terms. |
| **Backup and restore** | Backing up Tether is one standard SQL Server backup, which holds every message and every attachment. Schedule it nightly with SQL Server Agent or the backup tool you already use. Restoring is a step-by-step procedure in the runbook, and a supplied script then re-reads every attachment and checks it against the checksum recorded when it was uploaded. |

---

## Resiliency

**A standby server takes over when the first one fails.** Run a second Tether server beside the first. One is active and serves everyone. The other stands by, is checked around the clock, and **takes over on its own in about half a minute** if the active one fails. The two servers can share one database, or each can have its own. No load balancer is involved, and a one-server install works exactly as before.

```mermaid
flowchart TB
    Apps["Desktop apps"]
    A["Server A<br/>(Active)"]
    B["Server B<br/>(Standby)"]
    DB[("Database")]
    Apps ==>|in use| A
    Apps -.->|ready| B
    A ==> DB
    B -.-> DB
```

<sub>Shown with one shared database. Each server can have its own instead.</sub>

1. **The active server stops.** A crash, a hung process, a lost virtual machine or a power failure all count.
2. **The standby takes over.** Within about half a minute it notices and becomes the active server by itself. Nobody has to be called.
3. **Desktop apps reconnect on their own.** Each Tether desktop app asks both servers which one is active, connects to it, and catches up on anything it missed.
4. **People carry on.** Every message already sent is safe, because messages live in the database and not in the server. Nobody signs in again. Start to finish, the interruption is about half a minute to a minute.

| Feature | What it does |
|---|---|
| **Always ready** | The standby runs all the time and keeps checking that it is ready to take over, for example that its certificate is valid. Each server reports its own health, so your monitoring flags a standby that has a problem long before the day it is needed. |
| **A Servers view** | Tether admins see every server from the desktop app: which one is active, its version, how long it has been up and whether it is ready. From there they can hand the active role to the other server, which takes seconds and is recorded in the audit trail. |
| **Upgrades without downtime** | Patch or upgrade one server while the other serves, then switch. People see a few seconds of reconnecting in place of a maintenance window. |
| **Never two in charge** | The right to be active is a short lease held in the database. A server that cannot renew it stops serving by itself before the other is allowed to take over, so the two never answer at once. |
| **Screen shares keep playing** | Shared screens travel PC to PC and never through the server, so a share in progress keeps flowing while the servers switch. |
| **Meeting links still open** | An invite link that reaches the standby is passed straight to the active server. You can also give links one shared name that either server answers. |
| **One shared database** | The simpler setup: both servers use the same SQL Server. It covers the Tether server or its machine failing and makes patching painless. The database itself is protected by your backups. |
| **A database for each server** | For more protection, give each server its own SQL Server. The second one holds a synchronized copy of every message and attachment. If the first database is lost, a Tether admin switches to the copy from the Servers view, which shows whether the copy is fully up to date before they confirm. This setup needs SQL Server Enterprise edition. |

---

## Screen sharing

**Screen sharing with no media server and no viewer limit.** Present your screen to a channel and anyone in it can watch. **The picture travels directly between people's PCs and never passes through the Tether server.** Viewers pass the video on to later viewers, so one presenter can reach a whole organization.

```mermaid
flowchart TB
    subgraph SiteA["Site A"]
        P(("Presenter"))
        A1(("Viewer"))
        A2(("Viewer"))
        A3(("Viewer"))
        A4(("Viewer"))
        A5(("Viewer"))
        A6(("Viewer"))
        A7(("Viewer"))
        P --> A1 & A2 & A3
        A1 --> A4 & A5
        A3 --> A6 & A7
    end
    subgraph SiteB["Site B"]
        B1(("Viewer"))
        B2(("Viewer"))
        B3(("Viewer"))
        B4(("Viewer"))
        B1 --> B2 & B3 & B4
    end
    P ==>|one stream between sites| B1
```

<sub>Thin arrows: PC to PC within a site. Thick arrow: the one stream that crosses between sites.</sub>

1. **The presenter's PC compresses the screen once.** It turns the screen into a single compressed video stream (H.264, the format most online video uses) at a fixed quality of about 4 Mbps. Everyone receives that same stream, so the presenter's PC does no extra work per viewer.
2. **Viewers relay.** Each viewer's app passes the same video on, unchanged, to viewers who join later. The Tether backend service decides who feeds whom, and records who watched in the audit trail.
3. **Each site gets one stream.** A viewer is fed by someone at their own site whenever possible. A second location then needs only one copy of the video to cross the link between sites, about 4 Mbps in total, whether five people are watching there or fifty.
4. **The relay tree repairs itself.** The relay tree is the map of who is feeding whom. When someone stops watching, the viewers they were feeding ask the backend service for a new source and carry on.

| Feature | What it does |
|---|---|
| **View-only, by design** | No remote control and no audio. Tether assumes you are already talking, by phone or in the room. |
| **Encrypted on every leg** | Every hop between two PCs is encrypted (DTLS-SRTP). The keys are agreed over each person's signed-in connection to the backend service, and only the backend service introduces PCs to each other. |
| **Nothing recorded** | No media is stored anywhere. What is recorded is that a share happened, who presented and who watched. |
| **Clear about the source** | While you watch, the screen share pane in your Tether desktop app names who is presenting and which colleague's PC is relaying the video to you. |
| **Tunable** | The IT administrator sets how many viewers a presenter's PC and a relaying PC may each feed. Sites are named when Tether is installed, and a single-site install simply skips the site rules. |

![A screen share in the release-4-2 channel: the presenter's release checklist spreadsheet in the viewer pane above the conversation, marked view only.](docs/img/tether-screen-share.webp)

---

## Meetings

**Meetings that start in chat and end up in the calendar.**

| Feature | What it does |
|---|---|
| **New meeting** | Pick a title, a time and the people. Tether makes a meeting channel with everyone in it and a link that opens straight into it. |
| **Outlook invites** | Copy the invite text and link, or have Tether open a classic Outlook meeting request with the attendees, title, time and link filled in. Nothing is sent until you send it. |
| **Public or private** | A public meeting lets anyone with the link join. In a private one, someone who was forwarded the link can ask to join while a share is live, and anyone already watching can let them in. |
| **Status from your calendar** | Optional and off by default: the Tether desktop app reads your free/busy time from Exchange and sets "In a meeting until 3:00" for you. It asks for free/busy only, so meeting subjects never leave your machine, and the service never reads anyone's calendar. |

![The New meeting dialog: a title, a date and time, private or public, an archive date, and five attendees picked from the directory.](docs/img/tether-new-meeting.webp)

---

## What Tether leaves out, on purpose

Each of these would add infrastructure that you would then have to host, patch and back up.

- ❌ **Voice and video calls.** No media servers, no audio devices to support.
- ❌ **Remote control** of a shared screen.
- ❌ **Web and mobile apps.** Tether is a Windows desktop app.
- ❌ **Federation** with other organizations or other chat systems.
- ❌ **Built-in AI features.** Tether has no model and no inference endpoint.
- ❌ **An app directory** or workflow automation.

> **Planned after the first release:** bot accounts that can post in channels they are added to, group direct messages, and favorites on the People tab.

---

## Requirements

**What you need to run it.**

| Component | Requirement |
|---|---|
| **Directory** | An Active Directory domain, with a certificate authority your workstations trust. |
| **Service host** | Windows Server with the .NET 10 and ASP.NET Core 10 runtimes. No IIS. |
| **Database** | SQL Server 2025 with Full-Text Search and FILESTREAM enabled. |
| **Workstations** | Domain-joined Windows 11 with the .NET 10 Desktop runtime. |
| **Screen share** | Wired gigabit workstations that can reach each other on UDP 51000–51039, with no address translation between them. Between sites: 10 Mbps free per share and a round trip of 100 ms or less. |
| **Standby server** | Optional. A second Windows Server with the same runtimes, either connected to the same database or with a SQL Server of its own (Enterprise edition on both) holding a synchronized copy. The Group Policy setting that tells desktop apps where the server is then lists both addresses. |
| **Size** | Designed for an organization of around a hundred people, and load tested with 300 connected at once on one server and one database. That is not a hard cap, but Tether runs as a single service, so a much larger organization should test at its own size first. |
| **Built with** | .NET 10, ASP.NET Core and SignalR on the server, WPF for the desktop app, Entity Framework Core and SQL Server underneath. |

---

## Getting Tether

The first release is coming soon. When it is published, download it from the [Releases](../../releases) page. Each release is one folder with a checksum for every file. The installation and operations runbook included with the release walks an IT administrator through install, upgrade, rollback, backup and restore.

## License

**Free to use, read and change.** Tether is released under the [Apache License 2.0](LICENSE) by Haptonos LLC.

## Contact

Questions about Tether? Email [alan@haptonos.com](mailto:alan@haptonos.com?subject=Tether).

<sub>© 2026 Haptonos LLC</sub>
