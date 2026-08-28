🎵 YouTube Music Playlist Downloader

A Windows desktop application for downloading songs from YouTube Music playlists with automatic metadata and album artwork.

The application provides a simple graphical interface for downloading playlists while showing the current song, download progress, album artwork, and download status.

✨ Features
🎵 Download complete YouTube Music playlists
🔗 YouTube Music playlist URL input
🖥️ Windows GUI built with C#
📥 Download songs one at a time
🏷️ Automatically retrieve and apply song metadata
🖼️ Album artwork preview
💿 Download and embed album artwork
👤 Artist metadata
🎵 Song title metadata
💿 Album metadata
⏭️ Automatically skip songs that have already been downloaded
❌ Cancel an active playlist download
🐛 Optional debug logging
📋 Clean simplified output when debug mode is disabled
📊 Download status/progress information
📁 Configurable download location
🔄 Continue processing the playlist when individual songs fail
🧹 Temporary file handling and cleanup
🖥️ Interface

The application is designed around a simple Windows GUI.

🔗 Playlist URL

Paste a YouTube Music playlist URL into the playlist URL field.

Example:

https://music.youtube.com/playlist?list=YOUR_PLAYLIST_ID

The application processes the playlist and works through each track individually.

📥 Download Process

When Download Playlist is pressed, the application:

Validates the playlist URL.
Loads the playlist.
Finds the available tracks.
Processes each track sequentially.
Checks whether the song already exists.
Skips existing files when appropriate.
Downloads the audio for new songs.
Retrieves metadata.
Retrieves album artwork.
Displays the album artwork in the GUI.
Embeds metadata into the audio file.
Saves the completed file.
Moves to the next track.

A typical download looks like:

[DOWNLOADING] Artist - Song Name
[METADATA] Retrieving song information...
[ARTWORK] Downloading album artwork...
[DOWNLOADED] Artist - Song Name
🏷️ Metadata

The downloader automatically handles song metadata.

Metadata may include:

Title
Artist
Album
Album Artist
Track Number
Disc Number
Year
Genre

Example:

Title: Example Song
Artist: Example Artist
Album: Example Album
Album Artist: Example Artist
Track: 1
Year: 2026

The metadata is written into the downloaded audio file where supported.

🖼️ Album Artwork

The application retrieves album artwork for the currently processed song.

The artwork is displayed in the GUI while the song is downloading.

Artwork can also be embedded into the downloaded audio file.

If artwork cannot be found, the download can continue without it.

⏭️ Existing Songs

The downloader checks whether a song has already been downloaded.

If the file already exists, it is skipped.

Example:

[SKIPPED] Artist - Song Name
Reason: File already exists

This means the same playlist can safely be processed again without unnecessarily downloading every song.

For example:

Playlist
├── Song 1       → SKIPPED
├── Song 2       → SKIPPED
├── Song 3       → DOWNLOADED
├── Song 4       → SKIPPED
└── New Song     → DOWNLOADED
❌ Cancel Download

The Cancel button allows an active playlist operation to be stopped.

When cancellation is requested, the application stops processing additional songs.

Example:

[INFO] Cancellation requested.
[INFO] Stopping playlist download...
[INFO] Download cancelled.

The application remains open and can be used again after the operation has stopped.

🐛 Debug Information

The application includes a Debug Information checkbox.

This controls how much information is displayed in the log/output area.

Debug Disabled

When debug mode is disabled, the interface shows only useful high-level information.

Example:

Playlist:
https://music.youtube.com/playlist?list=XXXXXXXX

[DOWNLOADING] Example Artist - Example Song
[DOWNLOADED] Example Artist - Example Song

[SKIPPED] Another Artist - Another Song

[DOWNLOADING] Third Artist - Third Song
[DOWNLOADED] Third Artist - Third Song

This keeps the interface clean during normal use.

Debug Enabled

When debug mode is enabled, additional information is displayed.

Example:

[DEBUG] Starting playlist processing
[DEBUG] Playlist URL validated
[DEBUG] Loading playlist
[DEBUG] Playlist loaded successfully
[DEBUG] Number of tracks: 25
[DEBUG] Processing track 1/25
[DEBUG] Track title: Example Song
[DEBUG] Artist: Example Artist
[DEBUG] Searching for metadata
[DEBUG] Metadata found
[DEBUG] Searching for album artwork
[DEBUG] Artwork found
[DEBUG] Starting audio download
[DEBUG] Download completed
[DEBUG] Applying metadata
[DEBUG] Applying album artwork
[DEBUG] Saving output file
[DEBUG] Track processing completed

Debug mode is primarily intended for troubleshooting.

📊 Download Status

The application provides status information while the playlist is being processed.

Possible statuses include:

[INFO]
[DEBUG]
[DOWNLOADING]
[DOWNLOADED]
[SKIPPED]
[WARNING]
[ERROR]
[CANCELLED]

The normal interface keeps this information short and readable.

📁 Downloaded Files

Downloaded music is saved to the selected download directory.

The final structure depends on the configured organization settings.

Example:

Downloads/
│
├── Artist Name/
│   └── Album Name/
│       ├── 01 - Song One.mp3
│       ├── 02 - Song Two.mp3
│       └── 03 - Song Three.mp3
│
└── Another Artist/
    └── Another Album/
        └── 01 - Another Song.mp3
⚙️ Configuration

The application allows the user to select where downloaded music should be stored.

Example:

C:\Users\Username\Music\YouTube Music

Use the Browse button in the GUI to select another folder.

🧱 Project Structure

The project is structured as a C# desktop application.

YouTubeMusicDownloader/
│
├── YouTubeMusicDownloader.sln
│
├── YouTubeMusicDownloader/
│   │
│   ├── Program.cs
│   ├── MainForm.cs
│   ├── MainForm.Designer.cs
│   ├── MainForm.resx
│   │
│   ├── Downloader.cs
│   ├── Metadata.cs
│   ├── AlbumArt.cs
│   ├── Playlist.cs
│   │
│   ├── Properties/
│   │   ├── AssemblyInfo.cs
│   │   └── Resources.resx
│   │
│   └── bin/
│
├── README.md
├── LICENSE
└── .gitignore

Note: If your current source files use different class names, update this section to match the actual files in your project.

🔧 Building From Source
Requirements
Windows 10 or Windows 11
Visual Studio 2022 or newer
.NET SDK/runtime required by the project
Internet connection
Required downloader dependencies used by the project
Clone the Repository
git clone https://github.com/yeasbbys/YouTubeMusicDownloader.git

Enter the project directory:

cd YouTubeMusicDownloader

Open the solution:

YouTubeMusicDownloader.sln

Then build the project from Visual Studio.

▶️ Running

After building the application, run the generated executable.

For example:

bin/
└── Release/
    └── YouTubeMusicDownloader.exe
🛠️ Troubleshooting
Playlist Does Not Load

Check that:

The playlist URL is correct.
The playlist is accessible.
You have an internet connection.
The playlist is not private/restricted.
Required downloader components are installed.

Try enabling Debug Information to see more details.

Song Is Skipped

If a song displays:

[SKIPPED]

the application has determined that the song already exists or does not need to be downloaded.

Check the selected download directory.

Album Artwork Does Not Appear

Possible causes include:

Artwork could not be found.
The metadata source did not provide artwork.
The artwork URL could not be accessed.
The song's metadata could not be matched correctly.

The audio download can still proceed when artwork is unavailable.

Metadata Is Incorrect

Metadata is retrieved automatically and may occasionally be incorrect.

Enable Debug Information to see what information is being retrieved for the current track.

Download Fails

Enable Debug Information and reproduce the problem.

Look for:

[ERROR]
[WARNING]
Exception
Failed

When reporting an issue, include the relevant debug output.

Do not include passwords, authentication tokens, cookies, or other private information.

📝 Example Session

A normal playlist download may look like:

Playlist:
https://music.youtube.com/playlist?list=XXXXXXXX

[DOWNLOADING] The Example Band - Example Song
[DOWNLOADED] The Example Band - Example Song

[SKIPPED] The Example Band - Another Song

[DOWNLOADING] Example Artist - New Song
[DOWNLOADED] Example Artist - New Song

Playlist download completed.

With debug mode enabled:

[DEBUG] Initializing downloader
[DEBUG] Playlist URL received
[DEBUG] Loading playlist
[DEBUG] Playlist loaded
[DEBUG] Tracks found: 3

[DEBUG] Processing track 1/3
[DEBUG] Checking existing files
[DEBUG] File does not exist
[DEBUG] Downloading audio
[DEBUG] Retrieving metadata
[DEBUG] Retrieving album artwork
[DEBUG] Updating album art preview
[DEBUG] Embedding metadata
[DEBUG] Saving file
[DEBUG] Track complete

[DEBUG] Processing track 2/3
[DEBUG] Checking existing files
[DEBUG] Existing file found
[DEBUG] Skipping track

[DEBUG] Processing track 3/3
[DEBUG] Downloading audio
[DEBUG] Retrieving metadata
[DEBUG] Retrieving album artwork
[DEBUG] Embedding metadata
[DEBUG] Track complete

[INFO] Playlist download completed
🔄 Changelog
v1.0.0
Added
YouTube Music playlist downloading
Windows GUI
Playlist URL input
Download location selection
Song download processing
Metadata processing
Album artwork retrieval
Album artwork preview
Existing-file detection
Skip functionality
Download cancellation
Debug information toggle
Normal/clean logging
Detailed debug logging
⚠️ Disclaimer

This application is intended for downloading content that you have the legal right or permission to download.

Users are responsible for complying with applicable copyright laws and the terms of service of the services they use.

Do not use this software to download or distribute copyrighted material without appropriate authorization.

📜 License

This project is licensed under the MIT License.

See the LICENSE file for the full license text.

❤️ Credits

Created by YOUR NAME

Built with:

C#
.NET
Windows GUI
[Downloader component]
[Metadata library]
[Album artwork/metadata source]
🐛 Reporting Issues

When opening an issue, please provide:

Application version
Windows version
Description of the problem
Steps to reproduce
Relevant debug output
Whether the problem occurs with one song or the entire playlist

Please remove any private information before posting logs.

⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub.

Thank you for using Bogan's YouTube Music Playlist Downloader! 
