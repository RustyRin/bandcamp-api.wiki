# Functions

## `get_album(album_url: String)`
- Returns an [album object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#album) from a given album URL

## `get_track(track_url: String)`
- Returns a [track object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#track) from a given track URL

## `get_artist(artist_urlL String)`
- Returns a [artist object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#artist) for a given artist URL. Should also work if given an album or track URL

## `get_label(label_url: String)`
- Returns a [label object](https://github.com/RustyRin/bandcamp-api/wiki/Bandcamp-api-Objects#label) for a given record label URL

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