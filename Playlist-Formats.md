# Playlist Formats in M3Unator

## Navigation
- [← Back to Wiki Home](Home)
- [← Using M3Unator](Using-M3Unator)
- [→ Troubleshooting](Troubleshooting)

## M3U vs M3U8

### M3U Format
- Basic playlist format
- ASCII encoding
- Wide compatibility
- Simple structure
- Best for basic needs

### M3U8 Format
- Extended playlist format
- UTF-8 encoding
- Better for special characters
- Additional metadata support
- Best for international content

## Basic Examples

### Simple M3U Playlist
```m3u
#EXTM3U
http://example.com/movies/action/movie1.mp4
http://example.com/movies/comedy/movie2.mkv
http://example.com/music/song1.mp3
```

### M3U8 with Metadata
```m3u8
#EXTM3U
#EXTINF:-1,Action Movie 1
http://example.com/movies/action/movie1.mp4
#EXTINF:-1,Comedy Movie 2
http://example.com/movies/comedy/movie2.mkv
#EXTINF:180,Song Title
http://example.com/music/song1.mp3
```

## Common Use Cases

### Video Collections
- Movies and TV shows
- Video tutorials
- Course materials
- Personal recordings

### Audio Libraries
- Music collections
- Podcasts
- Audiobooks
- Radio streams

### Mixed Media
- Educational content
- Entertainment playlists
- Personal archives
- Web media collections

## Player Compatibility

### Supported Players
- VLC Media Player
- Windows Media Player
- MPC-HC
- PotPlayer
- MPV
- IINA (macOS)

### Mobile Players
- VLC for Mobile
- nPlayer
- MX Player
- KMPlayer

## Best Practices

### File Organization
- Use consistent naming
- Group similar content
- Keep paths simple
- Test accessibility

### Format Selection
- Use M3U for basic needs
- Choose M3U8 for:
  - Special characters
  - International content
  - Extended metadata
  - UTF-8 requirements

### Playlist Management
- Regular testing
- Backup important playlists
- Verify media access
- Update as needed 

Need more help? Check out these guides:
- Having issues with playlists? Visit our [Troubleshooting](Troubleshooting) guide
- Want to learn advanced features? See [Advanced Usage](Advanced-Usage)
- New to M3Unator? Start with [Getting Started](Getting-Started)

---
[← Using M3Unator](Using-M3Unator) | [Troubleshooting →](Troubleshooting) 