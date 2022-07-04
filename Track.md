# Track Elements

### self.track_title
- String: Name of the track

### self.artist_title
- String: Name of artist of the track

### self.album_title
- String: Name of the album the track is from

### self.track_number
- Int: Track number

### self.date_published
- Int: A Unix timestamp of when the track was published to bandcamp

### self.date_released
- Int: A Unix timestamp of when the track was released

### self.date_last_modified
- Int: A Unix timestamp of when the track was last modified

### self.tags
- Array of strings: An array of the tags applied to the track by the artist

### self.price
- Dict: The price and currency of the track
    ```
    "amount": float,
    "currency": string (ISO 4217)
    ```

### self.album_art_url
- String: URL to the album art

### self.duration_seconds
- Float: The duration of the songs in seconds

### self.track_url
- String: The Bandcamp URL to the track

### self.album_url
- String: The Bandcamp URL to the album

### self.artist_url
- String: The Bandcamp URL to the artist

### self.available
- Boolean: True if the song is available to stream, False if not

### self.lyrics
- String: Lyrics to the track, if available