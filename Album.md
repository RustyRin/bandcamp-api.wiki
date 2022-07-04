# Album Elements

### self.album_title
- String: The title of the album

### self.artist_title
- String: The name of the artist

### self.tracks
- Array of [Track Objects](https://github.com/RustyRin/bandcamp-api/wiki/Track#track-elements): An array of all *available* tracks

### self.art_url
- String: URL link to the album art

### self.album_url
- String: URL link to the album bandcamp page

### self.artist_url
- String: URL link to the artist bandcamp page

### self.all_songs_available
- Boolean: True if all the songs are able to be streamed. False if they are not.

### self.price
- Dict: A dictionary of price of the album
    - `"amount"`: Float of the album price
    - `"currency"`: String of the 3 character currency identifier

### self.keywords
- Array of Strings: All the tags that the artist applied to their album

### self.publisher_title
- String: Who is publishing this album. Could be a record label, could be another artist

### self.preorder
- Boolean: True if the album is currently up for pre-order. False if it is not.

### self.album_bio
- String: The album biography or description

### self.date_released
- Int: The Unix timestamp of when the album was *originally* released

### self.date_published
- Int: The Unix timestamp of when the album was published on bandcamp. Not the same as released

### self.date_last_modified
- Int: The Unix Timestamp of when the last time the album page was last modified

### self.advanced
- Dict: A dictionary of things that might be useful
    ```
        "copyright": the form of copyright on bandcamp
        "ids":
            "artist_id": Int
            "album_id": Int
            "art_id": Int
            "seller_id": Int
        "featured_track": Int The track number in the album
        "email_required": Boolean If entering your email is required to download (mostly for free albums)
        "reviews": Array of dicts for reviews
            A review example:
            "username": String
            "profile_url": String
            "profile_picture": String URL to the image
            "review": String
            "favorite_track": String The name of the track. If blank then one was not given
        "suppoter": Array of dicts for people who have purchased the album
            "username": String
            "profile_url": String
            "profile_picture": String URL to the image
    ```