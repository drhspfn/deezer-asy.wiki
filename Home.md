Welcome to the deezer-asy wiki!


# Briefly
I will be brief, the library repeats the functionality of the original module [py-deezer](https://github.com/acgonzales/pydeezer)


# Usage
```python
from deezer_asy import DeezerAsy
import asyncio

loop = asyncio.get_event_loop()
ARL = "edit this"

deezer = DeezerAsy(ARL, loop=loop, _httpx=False)
```
## Search
### Tracks
```python
result = await deezer.search_tracks('post malone', limit = 1)
```
### Artists
```python
result = await deezer.search_artists('ivoxygen', limit = 1)
```
### Playlists
```python
result = await deezer.search_playlists("j-pop", limit = 1)
```
### Albums
```python
result = await deezer.search_albums('Beerbongs & Bentleys', limit = 1)
```

## Get by ID
```python
track_data = await deezer.get_track(track_id, with_cover = False)
```

## Download
```python
download = await deezer.download_track(track_data['info'], './', with_lyrics=True, with_metadata=True)
```