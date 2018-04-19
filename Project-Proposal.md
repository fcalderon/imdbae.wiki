https://www.themoviedb.org/documentation/api

IMDBae

We will be creating an app that will match users based on their location and their movie preferences. We will use the Google Maps API to get their location data so that we don’t match people up that are too far away, and the TMDb API to access movies. TMDb gives us the ability to search movies based on title, or based on filters like release date using their discover method. When a user signs up, we will have them select favorite movies from a few lists, the top movies from the last year, and the top movies of all time. We will then give them the option to search for and select any movies that were not on either list. From there, we will match users based on these selections; if they have a movie in common and are within a block of each other, then we will send both of them a notification that they have been matched. When users are matched they are both added to each other’s “contact list” and are able to initiate a chat from that UI. They can then start talking using a built-in chat client. 

Our database will hold onto the users’ username and password hash, along with their movie preferences and who they have matched with. We will have 3 pages for our app: login, movie selector, and chat. The chat page will contain have a list of people that you’re chatting with, along with the conversations you’ve had with them. 

https://docs.google.com/document/d/1JCR6aCrRH9-DIKkZdF2NK3d_gfy6EN3_pwTVPGTVoe8/edit