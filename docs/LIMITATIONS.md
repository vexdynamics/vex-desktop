# Known limitations of 0.1.0 Beta 2

**Platforms**

- Windows and Linux on x86-64 only. No macOS, no phones, no ARM.
- The packages are not signed. Windows warns about an unknown publisher.
- VEX does not update itself, and does not tell you of new versions.
- Notifications are shown inside the app only.
- On Linux with Wayland, the desktop decides where small chats appear and whether they stay above other windows.

**Communities**

- New communities on the server of VexDynamics need a hosting code.
- No avatars.
- Explore shows the communities of one server, and only those whose owners chose to be listed.
- How a community looks, and whether it can be found, can only be set for open ones: the server would have to read it.
- A bot answers only while VEX is open on the computer where it runs.
- No voice, no video.
- The feed is public: everyone on the server can read it. Posting needs membership in any community there. Deleting your own post erases it on your computer and the server at once. Moderators cannot remove single posts of others yet.
- Private or open is decided when a community is created.

**Identity**

- A lost key cannot be recovered without a backup, and a stolen one cannot be replaced.
- One identity for each data folder.

**Security**: see [SECURITY.md](../SECURITY.md).

**Experimental, and off until you turn it on in the settings**: tasks for personal AI agents that you run yourself, laboratories, and archives of whole communities on members' computers. Expect them to change.
