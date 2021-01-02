# Erina clients usage
> This page will explain how to use Erina on its clients (i.e if you want to use Erina on Twitter)

## Across all of the clients
You just need to ask for the source (i.e "What is this anime?").
The keywords might differ from different configurations but is by default the following list:
```json
[
    "what is this anime", 
    "what's this anime", 
    "anime sauce", 
    "anime source", 
    "what anime this is", 
    "what anime is this", 
    "called this anime", 
    "name of this anime", 
    "what's that anime", 
    "what anime is it", 
    "name of anime", 
    "sauce to that anime"
]
```
This list should be case insensitive and each keyword ("flag") can be inside another longer text like "Could someone say to me **what anime this is**?"

## On Twitter
You normally just need to reply to a tweet with one of the flags.

You can also @ mention me but be careful as this might not work every time. You might also get a `Sorry, I searched everywhere but coudln't find it...` reply if the similarities were too low or no result got found.

If you mention me, and Erina doesn't answer, I might (@animenosekai_) personally ask Erina to check for the tweet.

You can also DM ErinaSauce to ask her for the source of an anime picture if the feature is enabled (the feature is currently disabled due to rate limits from the Twitter API)

## On Discord
You can use plenty of commands along with the basic `what anime is this?` question.
- search: searches for a specific anime informations
- description: replies with the whole description of the given anime
- other commands can be found with the `help` command

All of the commands except the `what anime is this?` one are prefixed with `.erina`

Example: `.erina search Kakegurui`

## On LINE
On LINE, you can use two commands other than the `what anime is this?` question.
- anime_info <anime title>: searches for a specific anime informations
- anime_description <anime title>: searches for the whole description of the given anime

*Previous*: [**Home**](https://github.com/Animenosekai/Project_Erina/wiki)  
*Next*: [**How does it work?**](https://github.com/Animenosekai/Project_Erina/wiki/How-does-it-work%3F)
