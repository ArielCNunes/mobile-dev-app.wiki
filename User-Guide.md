# Movie Search App - User Guide

## Intro
This app is built to allow the user to look up movies/shows and get some quick information on them. The user can see a brief synopsis, who wrote it, how much money it made and so on. It also allows the user to watch the trailer, get more detailed info in the that movie's IMDB's webpage, and most importantly, **watchlist the movie/show.**

## Tab 1 - Movie Search
In the first tab, which is the main page, the user is presented with a search bar. That's all they'll see until they search for something. Once the user enters a valid title and hits the search button, a card will come up. The card will come up consisting of:
* Movie/Show poster
* Title
* Release year
* Age rating
* IMDB rating
* Runtime
* Genre

The user will also see four buttons at the top just before the card. The four buttons are:
* **Extra information ('question mark' icon) -** this option will take the user to another page within the app where there is more info about the movie such as the box office, the day the movie was released, who the writers are, and most importantly the synopsis. There is also a back button on this page so the user can return to the main page.
* **Trailer ('play' icon) -** This button will take the user to a YouTube search page where the title they have entered is there, all they need to do is to click on the video to watch the trailer.
* **More info ('exclamation mark' icon) -** This option takes the user to the IMDB's search page with the title already typed in there. One the user chooses the movie page they will be able to see all the info about the movie there.
* **Watchlist ('clock' icon) -** This button, once clicked, will add a certain movie to the next tab, which is the watchlist tab. Note: only the poster will be added.

All the information displayed here, including the poster, is taken from the [OMDB API](https://www.omdbapi.com).

## Tab 2 - Watchlist
This tab contains the user's watchlist. All the movies the user added from the previous tab will be here. The only button on this page is a button that allows the user to clear the watchlist, this would delete all the movies from there. It's worth pointing out that the movies stored here are stored in the device's local storage; what that means is that if the app gets closed or reloaded, the posters will still be there.

This page uses a grid system as a layout for the movies. Each row can hold up to four movies.

