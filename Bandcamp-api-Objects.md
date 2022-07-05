
# Album
### self.album_title
- String: title of the album

### self.artist_title
- String: title of the artist

### self.tracks
- Array of Track Objects

### self.art_url
- String: URL to the album art

### self.album_url
- String: Bandcamp link to the album

### self.artist_url
- String: Bandcamp link to the artist

### self.all_songs_available
- Boolean: True if all songs are able to be streamed

### self.price
- Dict: Contains the amount and currency of the price. "amount" is the amount it costs as a float. "currency" is the ISO-4217 representation of the currency.
```jsonc
{
    "amount": 0.00,
    "currency": "USD"
}
```

### self.keywords
- Array of Strings: Tags / Keywords that the artist applied to their album

### self.publisher_title
- String: Who published the album. Not necessarily the band who made it.

### self.preorder
- Boolean: True if the album is currently up for pre-order

### self.album_bio
- String: The biography / description of the album

### self.date_released
- Int: The Unix timestamp of when the album was originally released

### self.dare_published
- Int: The Unix timestamp of when the album was published to Bandcamp

### self.date_last_modified
- Int: The Unix timestamp of when the album was last modified

### self.advanced
- Dict: Dictionary of things that most people may not use bay may still be useful
```jsonc
{
    "copyright": String,
    "ids": {
        "artist_id": Int,
        "album_id": Int,
        "art_id": Int,
        "seller_id": Int
    },
    "featured_track": 1,        //Track number in the album
    "email_required": Boolean,    //If email is required for free download
    "reviews": [],                //Array of review dicts
    "supporters": []              //Array of users who have purchased the album
}
```

- Dict: Review Dictionary
```jsonc
{
    "username": String,
    "profile_url": String,
    "profile_picture": String,
    "review": String,
    "favorite_track": String    //If available. Will give the track name, not track number
}
```

- Dict: Supporter Dictionary
```jsonc
{
    "username": String,
    "profile_url": String,
    "profile_picture": String
}
```

# Artist

### self.artist_title
- String: Name of the artist

### self.artist_url
- String: Bandcamp URL to the artist

### self.bio
- String: The Artist Bio

### self.profile_picture_url
- String: URL to the artists profile picture

### self.location
- String: Where the artist is located, if one is given

### self.concerts
- Array of dicts
```jsonc
{
    "address": String,
    "venu": String,
    "date": Int,       //Unix timestamp when the concert is
    "url": String      //Link to a site related to the concert
}
```

### self.links
- Array of Strings: The links under the bio on a artists profile box.

### self.album_urls
- Array of Strings: Links to every album from the artist page

# Track

### self.track_title
- String: Title of the song

### self.artist_title
- String: Name of the artist of the track

### self.album_title
- String: Title of the album the track is from

### self.track_number
- Int: The number the song is from in the album

### self.date_published
- Int: The Unix timestamp of when the track was published

### self.date_released
- Int: The Unix timestamp of when the track was released

### self.date_last_modified
- Int: The Unix timestamp of when the track was last modified

### self.tags
- Array of Strings: All the tags that were assigned for the track

### self.price
- Dict: The amount and currency of the track
```jsonc
{
    "amount": Float,
    "currency": String
}
```

### self.album_art_url
- String: URL to the album art

### self.duration_seconds
- Float: How long the song is in seconds

### self.track_url
- String: Bandcamp link to the track page

### self.album_url
- String: Bandcamp link to the album page

### self.artist_url
- String: Bandcamp link to the artist page

### self.available
- Boolean: True if it is available to be streamed for free

### self.lyrics
- String: The lyrics to the song, if available

# Label

### self.label_title
- Sting: The name of the label

### self.location
- String: The location of the label

### self.bio
- String: The bio / description of the record label

### self.links
- Array of strings:  Links given by the label

### self.bands
- Array of dicts: Bands under the record label
```jsonc
{
    "name": String,
    "location": String,
    "picture": String,
    "url": String
}
```

### self.albums
- Array of dicts: Albums released by the record label
```jsonc
{
    "title": String,
    "artist": String,
    "art_url": String,
    "url": String
}
```

### self.merch_url
- String: Bandcamp link to their merch page

### self.subscription_url
- String: Bandcamp link to their subscription

### self.community_url
- String: Bandcamp link to their community page

### self.profile_picture_url
- Srting: Bandcamp link to the labels profile picture

# NewAndNotable

### self.albums
- Array of NewAndNotableAlbum object

# NewAndNotableAlbum

### self.album_artist
- String: Artist of the album

### self.album_title

- String: Title of the album

### self.album_art
- String: URL to the album art

### self.album_url
- String: Bandcamp link to the album

### self.genre
- String: Genre of the album

### self.date_published
- Int: The Unix timestamp of when the new and notable was published

### self.date_last_modified
- Int: The Unix timestamp of when the new and notable was last edited

### self.description
- String: The album description by bandcamp about this album

### self.advanced
- Dict: Some things that may be useful
```jasonc
{
    "band_id": Int,
    "album_id": Int,
    "art_id": Int,
    "featured_track_id": Int
}
```

# Charts

### self.albums
- Array of ChartsAlbum

# ChartsAlbum

### self.album_artist
- String: Album artist

### self.album_title
- String: Title of the album

### self.artist_url
- String: Bandcamp link to the artist

### self.album_url
- String: Bandcamp link to the album

### self.genre
- String: Genre of the album

### self.artist_location
- String: Location of the artist, if available

### self.date_published
- Int: Unix timestamp of when the album was published

### self.featured_track
- Dict: The featured track of the album
```jasonc
{
    "title": String,
    "id": Int,
    "duration": Float    //Duration in seconds
}
```

# SalesFeed

### self.sold_time
- Float: Unix time at which sales were grabbed

### self.purchases
- Array of Items: All provided items sold. See next class.

# Item

### self.price
- Dict: Price, paid and currency 
```jsonc
{
    "price": Float,
    "paid": Float,
    "currency": String
}
```

### self.description
- String: Description of the item

### self.type
- String: The type of item.

### self.url
- String: Bandcamp link to the item

# BandcampWeekly

### self.date_released
- Int: Unix timestamp of when it was released

### self.date_published
- Int: Unix timestamp of when it was published

### self.image_url
- String: Link to the episode art

### self.stream_url
- String: Link to the audio stream of the episode

### self.duration_seconds
- Float: Duration of the episode in seconds

### self.episode_title
- String: Title of the episode

### self.series_title
- String: Title of the series. (A normal episode or say the Hip-Hop Show)

### self.episode_description_long
- String: Long description of the episode

### self.episode_description_short
- String: Short description of the episode

### self.episode_subtitle
- String: Episode subtitle

### self.episode_id
- Int: Episode ID

### self.tracks
- Array of BandcampWeeklyTrack objects

# BandcampWeeklyTrack

### self.art_url
- String: URL to the album art

### self.album_title
- String: Title of the album that the track is from

### self.label_title
- String: Label that the track is fomr

### self.price
- Dict: Price of the track
```jsonc
{
    "amount": Float,
    "currency": String
}
```

### self.artist_url
- String: Bandcamp link to the artists page

### self.album_url
- String: Bandcamp link to the album page

### self.track_url
- String: Bandcamp link to the track page

### self.track_title
- String: The name of the song

### self.artist_title
- String: The name of the artist who wrote the song

### self.location
- String: Location of that artist, if available

### self.start_timecode
- Float: Time in seconds when the song starts in the Bandcamp Weekly Episode

# Bandcamp Daily Story

### self.title
- String: Title of the article

### self.author
- String: Author of the article

### self.description
- String: Description of the article

### self.headline
- String: The headline of the article

### self.main_image_url
- String: Link to the main image from the article

### self.story_type
- String: The type of article. See [the list here](https://daily.bandcamp.com/#all-nav)

### self.linked_in_text
- String: Things linked in the text of the article

### self.linked_medi
- None: This is currently not used

### self.text
- String: The text of the article

### self.date_published
- Int: Unix timestamp of when the article was published

### self.date_last_modified
- Int: Unix timestamp of when the article was last modified

### self.images
- Array of Strings: Link to all the images inside the article

### self.tags
- Array of tags applied to the article

# ArtistResults

### self.artist_title
- String: Title of the artist

### self.location
- String: Location of the artist, if available

### self.genre
- String: Genre of the artist

### self.tags
- Array of String: Tags applied to the artist

### self.image_url
- String: Artist profile picture

### self.artist_url
- String: Bandcamp link to the artist page

# AlbumResults

### self.album_title
- The title of the album

### self.artist_title
- String: The name of the album

### self.total_tracks
- Int: How many songs there are in the album

### self.duration_seconds
- Int: How long the album is. This is a rounded estimate and not accurate

### self.date_released
- Int: Unix timestamp of when the album was released. This is a rounded estimate and not accurate

### self.album_url
- String: Bandcamp link to the album page

### self.tags
- Array of Strings: Tags applied to the artist

### self.album_art_url
- String: Album art

# TrackResults

### self.track_title
- String: Name of the song

### self.album_title
- String: Name of the album of the track

### self.artist_title
- String: Name of the artist of the track

### self.date_released
- Int: Unix timestamp of when the track was released. This is a rounded estimate and not accurate

### self.album_art_url
- String: Link to the album art

### self.track_url
- String: Bandcamp link to the track

# FanResults

### self.results
- String: Username of the fan

### self.fan_url
- String: Bandcamp link to the fan profile

### self.genre
- String: What genre the fan likes the most

### self.profile_picture
- String: Link to the users profile picture