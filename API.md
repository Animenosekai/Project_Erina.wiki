# API
> This is the docs for the API

ErinaServer comes with (for now) one out of the box configured endpoint which you can set as a Public API (with no restrictions, anyone can access it) or as a Private API (which requires a key to access it)

The docs for the APIs are also available at the root of the ErinaAPI endpoint `/erina/api/` (accessible with my server at https://animenosekai.herokuapp.com/erina/api). There, you can find examples for the APIs.

## Endpoints
### `GET` /erina/api/search
> Search an anime by image, title, or AniList ID

#### Arguments
- anilistID: The AniList ID of the anime that you want to search for
- anime: The title of the anime that you want to search for
- image: An URL, a path (on the server) or a base64 string of the image you want to search for
- client: *`Optional`* If you want a specific Erina Client format (Line, Discord or Twitter for an image search)
- minify: *`Optional`* If you want to minify the response
- format: *`Optional`* If you want a specific type of response (text, html or json)
- key: *`Required if Private API`* The API key to access the endpoint

For the `anilistID`, `anime` and `image` arguments, only one is required

Each response object has its "docType" attribute which defined which kind of object you received

The object received by a search with the `image` argument will send an object with a docType of "IMAGE_SEARCH".  
This object contains at least one other object, the `detectionResult` object which has either a docType of `ERINADB`, `IQDB`, `SAUCENAO` or `TRACEMOE`

If not `null`, the `animeResult` object has a docType of `ANILIST` and contains the information about the detected anime (coming from the AniList API or the Erina AniList Caches)

### `GET` /erina/api/auth
> Gives information about the current user if the API is set to be private

#### Arguments
- key: The API key to authentificate the user
- preciseStats: *`Optional`* If you want the endpoint to return precise usage stats (all of the timestamps when the key was used)
- minify: *`Optional`* If you want to minify the response
- format: *`Optional`* If you want a specific type of response (text, html or json)

## Private API
You can define your ErinaAPI endpoints to be private under the `Config` section of ErinaAdmin (under the category `Server`)

When the `Public API` configuration is turned off, you will need to use a key in order to use the APIs.
You can issue and manage all of your keys in the `API` section of ErinaAdmin.

*Previous*: [**How does it work?**](https://github.com/Animenosekai/Project_Erina/wiki/How-does-it-work%3F)  
*Next*: [**Installation**](https://github.com/Animenosekai/Project_Erina/wiki/Installation)
