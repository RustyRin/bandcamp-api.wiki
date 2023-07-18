# Functions

## `get_album(...)`
Arguments:
- `album_url`: If supplied with a URL it will do a *fuzzy search* for the album. This might return bad results if used.
    - Type: `str`
- `album_id` and `artist_id`: To both be used in conjunction with one another. This plugs the IDs right into the API. This is faster than using URL.
    - Type: `int` or `str`

Returns:
- [Album object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#album)

## `get_track(...)`
Arguments:
- `track_url`: If supplied with a URL it will do a *fuzzy search* for the track. This might return bad results if used.
    - Type: `str`
- `track_id` and `artist_id`: To both be used in conjunction with one another. This plugs the IDs right into the API. It is faster than using URL.
    - Type: `int` or `int`

Returns:
- [Track object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#track)

## `get_artist(...)`
Arguments:
- `artist_url`: If supplied with a URL it will perform a *fuzzy search* for the artist. This might return bad results if used.
    - Type: `str`
- `artist_id`: Plugs the ID into the API. This is faster than using URL
    - Type: `int` or `str`

Returns:
- [Artist object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#artist) 
- [Label object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#label).  This also returns a label because I see this function sort of a catch all.

## `get_label(...)`
Arguments:
- `label_url`: If supplied with a URL it will perform a *fuzzy search* for the label. This might return bad results if used.
    - Type: `str`
- `label_id`: Plugs the ID into the API. This is faster than using URL.
    - Type: `int` or `str`

Returns:
- [Label object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#label)

## `daily_latest(num_to_get: Int)`
- Returns a list of URLs to the latest Bandcamp Daily articles

## ` daily_best_of(section_slug: String, num_to_get: Int)`
- Returns a list of the latest Bandcamp Daily articles *within* a given "best of" section. There will eventually be a function to get all available section slugs, but until then see [here](https://daily.bandcamp.com/#all-nav)

## `daily_franchise(section_slug, num_to_get)`
- Returns a list of the latest Bandcamp Daily articles *within* a given "franchise" section. There will eventually be a function to get all available section slugs, but until then see [here](https://daily.bandcamp.com/#all-nav)

## `daily_genre(section_slug: String, num_to_get: Int)`
- Returns a list of the latest Bandcamp Daily articles *within* a given "genres" section. There will eventually be a function to get all available section slugs, but until then see [here](https://daily.bandcamp.com/#all-nav)

## `daily_get_story(story_url: String)`
- Returns a [story object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#bandcamp-daily-story) for a given Bandcamp Daily article URL

## `new_and_notable(num_to_get: Int)`
- Returns a [NewAndNotable object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#newandnotable) which is just a wrapper for the albums list with hold [NewAndNotableAlbum](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#newandnotablealbum) object.  
**WARNING: This function is *very* slow! It has to guess and check for the latest ID**

## `get_genres()`
- Returns a list of strings containing all the main Bandcamp genres

## `get_subgenres(main_genre: String)`
- For a given main genre, returns all the Bandcamp sub-genres

## `charts(main_genre: String, subgenre: String, sort: String, format: String, page: Int)`
- Returns a [Charts object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#charts) with is just a wrapper for [ChartAlbum](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#chartsalbum). It returns a list of albums form [Bandcamp Discover](https://bandcamp.com/#discover) section of their homepage.  
You can filter by all of the given arguments, but they are all optional.

## `sales_feed()`
- Returns a [SalesFeed object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#salesfeed). It *mainly* contains a list of items sold as [Item objects](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#item) in an array.  
In the future there should be a function to get the sales feed for a given Unix timestamp.

## `bandcamp_weekly(id: Int)`
- Returns a [BandcampWeekly object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#bandcampweekly) for a given ID. If no ID is given than it is assumed the latest is wanted. There is a element of the object that contains an array of [BandcampWeeklyTrack objects](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#bandcampweeklytrack) which contain information about the tracks featured in a given Bandcamp Weekly episode.

## `search_artist(search_string: String)`
- Returns a [ArtistResults object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#artistresults). Further testing needs to be done for non-standard character.

## `search_albums(search_string: String)`
- Returns a [AbumResults object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#albumresults). Further testing needs to be done for non-standard character.

## `search_tracks(search_string: String)`
- Returns a [TrackResults object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#trackresults). Further testing needs to be done for non-standard character.

## `search_fans(search_string: String)`
- Returns a [FanResults object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#fanresults). Further testing needs to be done for non-standard character.