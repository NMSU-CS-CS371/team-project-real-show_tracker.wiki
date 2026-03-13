# Welcome to the show_tracker wiki!

This is a project for NMSU CSCI 3710. This tool allows users to keep track of, organize, and share what they are currently watching, want to watch, and have already watched.

## End User Profile:

This tool is intended for fans of anime or tv shows who regularly watch shows on platforms like Netflix, Hulu, Disney+, Max, Crunchyroll, and more.
### Capabilities:
Users might be comfortable with streaming services, notifications, customization/personalization, social platforms, and are willing to create an account if desired.
### Deficiencies:
Users might forget episode progress across platforms, miss the release of new content, spend too much time deciding what to watch, cannot easily share and receive recommendations with friends.
### Goals:
* Easily track progress across streaming services
* Keep a "Backlog" list of shows to watch in the future
* Share and receive recommendations and show opinions friends
* Spend less time figuring out what to watch
### "Why would I pick the Show-Tracker"?
* Ad-Free
* Clean and simple UI without sacrificing functionality
* Integrated social features
### User-based design:
* Needs to be simple for people of any level of tech background, but have advanced options for more experienced users.
* It should be easy to add or track a show (don't want to take 100 steps to do 1 thing)
* Should work well on mobile devices because people will typically have their phone while watching TV, not a computer.
* The most recently watched show should be immediately available upon launch.

<br> <br>

## Example User Stories:
* As a **new user**, I want to create an account so that I can save and track the shows/movies that I watch across multiples sessions.
* As a **returning user**, I want to log in to my account so that I can access my lists of show or movies and track relevant information.
* As a **user**, I want to search for Movies and TV shows by title so that I can add what I watch to my tracker.
* As a **user**, I want to be able to mark something as watched/unwatched so that I track my progress through a series or collection.

<br> <br>

## (Draft) Problem Statement:
### Introduction:
Oftentimes, a fan of anime or TV shows will have to juggle multiple streaming platforms _(eg. Netflix, Hulu, Disney+, HBOMax, Crunchyroll, etc.)_ to watch their desired content. Usually, each of these platforms will provide their own watch history but people can't easily track their progress across services or manage their watch lists in a single place. Users are also at risk of losing their progress in a series if the streaming service removes the show or inaccurately tracks their progress.
### Problem Overview:
The goal of the 'Show-Tracker' project is to create a working, cross-platform, show tracking tool that helps users organize what they:
* are currently watching
* plan to watch
* have already watched

This tool will allow users to:
* add or remove shows from lists
* log episode progress
* share lists and recommendations with others
* rate individual episodes and log their opinions

The forseable challenges include creating a strong UI _(intuitive, scalable with large lists, works well with different devices, etc.)_ and support multiple streaming services.

# Domain Model:

The domain focuses on tracking movies, tv shows, and anime (including their episodes) for users. The domain model captures the essential entities, their attributes, and relationships in the problem space.


## Domain Entities and Their Attributes

- **User** – a person who tracks shows and episodes.  
  - **Attributes:**  
    - username
    - email
    - dateJoined
    - watchLists
- **watchLists** – a collection of movies and/or shows.
    - shows
    - movies
    - completionRate

- **Movie**
  - **Attributes:**  
    - title
    - description 
    - director
    - releaseYear
    - totalRuntime
    - hasWatched and dateWatched

- **Show** – a television series, which may have multiple seasons.  
  - **Attributes:**  
    - title
    - description 
    - releaseDate 
    - seasonCount
    - episodeCount
    - totalRuntime
    - completionPercentage

- **Season** – a collection of episodes within a show.  
  - **Attributes:**  
    - seasonNumber
    - releaseYear

- **Episode** – an individual installment of a season.  
  - **Attributes:**  
    - episodeNumber (for overall show and current season)
    - title
    - runtime
    - hasWatched
- **Genre** – a category describing a show.  
  - **Attributes:**  
    - name

- **Rating** – a score or review provided by a user for a show or episode.  
  - **Attributes:**  
    - score 

## Relationships Between Entities

- **User has WatchLists** – each user has one or more watchLists.  
- **WatchLists contain Shows and Movies** – a watchList can contain multiple shows and movies.  
- **Show has Seasons** – a show contains at least 1 season (composition).  
- **Season has Episodes** – a season contains at least 1 episode (composition).  
- **Show belongs to Genres** – a show can belong to multiple genres, and a genre can include multiple shows (many-to-many).  
- **User rates Shows, Movies, or Episodes** – users can provide ratings for content they have watched/logged.  


## UML Class Diagram
UML diagram created and exported using _**app.smartdraw.com**_. _'mermaid'_ format conversion performed using GPT-5 mini _(3/13/2026, M.N.)_
```mermaid
classDiagram
    %% Classes
    class User {
        +username
        +email
        +dateJoined
        +watchLists
    }

    class WatchLists {
        +shows
        +movies
        +completionRate
    }

    class Movie {
        +title
        +description
        +director
        +releaseYear
        +totalRuntime
        +hasWatched
        +dateWatched
    }

    class Show {
        +title
        +description
        +releaseDate
        +seasonCount
        +episodeCount
        +totalRuntime
        +completionPercentage
    }

    class Season {
        +seasonNumber
        +releaseYear
    }

    class Episode {
        +episodeNumber
        +title
        +runtime
        +hasWatched
    }

    class Genre {
        +name
    }

    class Rating {
        +score
    }

    %% Relationships
    User "1" -- "0..*" WatchLists : has
    WatchLists "1" -- "0..*" Show : contains
    WatchLists "1" -- "0..*" Movie : contains
    Show "1" o-- "1..*" Season : has
    Season "1" o-- "1..*" Episode : has
    Show "1" -- "0..*" Genre : belongs to
    User "1" -- "0..*" Rating : rates
    Rating "1" -- "0..1" Show : for
    Rating "1" -- "0..1" Movie : for
    Rating "1" -- "0..1" Episode : for

``` <br>

---
