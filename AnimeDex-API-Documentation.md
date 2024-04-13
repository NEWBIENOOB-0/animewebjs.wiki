# AnimeDex API Documentation

## Overview

The AnimeDex API provides access to various anime-related data, sourced from Gogoanime and Anilist. Users can retrieve information on trending anime, search for specific anime, get details about episodes, access download URLs, discover recent releases, receive recommendations, explore popular anime, and check upcoming releases.

## Base URL
https://api.anime-dex.workers.dev/

## Routes

### 1. Home
- **Endpoint**: `/home`
- **Description**: Get trending anime from Anilist and popular anime from GogoAnime.
- **Example**:
  https://api.cloudyflare.workers.dev//home

### 2. Search
- **Endpoint**: `/search/{query}`
- **Description**: Search for anime by name.
- **Parameters**:
  - `{query}`: Anime name for searching.
- **Example**:
  https://api.cloudyflare.workers.dev//search/one-punch-man-dub

### 3. Anime Details
- **Endpoint**: `/anime/{id}`
- **Description**: Get details of a specific anime.
- **Parameters**:
  - `{id}`: Gogoanime anime ID.
- **Example**:
  https://api.cloudyflare.workers.dev//anime/one-punch-man-dub

### 4. Episode Stream URLs
- **Endpoint**: `/episode/{id}`
- **Description**: Get episode stream URLs.
- **Parameters**:
  - `{id}`: Gogoanime episode ID.
- **Example**:
  https://api.cloudyflare.workers.dev//episode/one-punch-man-dub-episode-1

### 5. Episode Download URLs
- **Endpoint**: `/download/{id}`
- **Description**: Get episode download URLs.
- **Parameters**:
  - `{id}`: Gogoanime episode ID.
- **Example**:
  https://api.cloudyflare.workers.dev//download/one-punch-man-dub-episode-1

### 6. Recent Releases
- **Endpoint**: `/recent/{page}`
- **Description**: Get recent animes from Gogoanime.
- **Parameters**:
  - `{page}`: Page number (1, 2, 3, ...).
- **Example**:
  https://api.cloudyflare.workers.dev//recent/one-punch-man-dub

### 7. Recommendations
- **Endpoint**: `/recommendations/{query}`
- **Description**: Get recommendations of anime from Anilist.
- **Parameters**:
  - `{query}`: Anime name.
- **Example**:
  https://api.cloudyflare.workers.dev//recommendations/one-punch-man-dub

### 8. Popular Anime
- **Endpoint**: `/gogoPopular/{page}`
- **Description**: Get popular animes from Gogoanime.
- **Parameters**:
  - `{page}`: Page number (1, 2, 3, ...).
- **Example**:
  https://api.cloudyflare.workers.dev//gogoPopular/

### 9. Upcoming Releases
- **Endpoint**: `/upcoming/{page}`
- **Description**: Get upcoming animes from Anilist.
- **Parameters**:
  - `{page}`: Page number (1, 2, 3, ...).
- **Example**:
  https://api.cloudyflare.workers.dev//upcoming/


