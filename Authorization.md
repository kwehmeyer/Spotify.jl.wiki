# Authorizing Spotify

Initially when running `using Spotify` you will be met with the following prompt

```Julia
julia> using Spotify
[ Info: Retrieving client credentials, which typically lasts 1 hour.
Instructions in /Users/kahlil/spotify_credentials.ini
┌ Warning: User needs to configure /Users/kahlil/spotify_credentials.ini
└ @ Spotify ~/.julia/packages/Spotify/o3kBp/src/authorization/client_credentials.jl:63
[ Info: When configured, `refresh_spotify_credentials()`.

```

If you do not have a Spotify Developer account you can sign up [here.](https://developer.spotify.com/dashboard/login).
Once you have an account create a new "App".

You will then need your `CLIENT ID` and `CLIENT SECRET`. Visit the `.ini` file created in your home directory and update lines 6,8 and 10 with your Spotify information.

Go back to the Developer Dashboard, click "Edit Settings", for Redirect URI use `http://127.0.0.1:8080` and Save.

Returning to your Julia REPL you can run `Spotify.refresh_spotify_credentials()'

Now try running a command. Like getting 20 tracks save in your library.

```Julia
potify.Library.library_get_saved_tracks()
[ Info: Starting asyncronous user authorization process. Try again later!
	Listening for authorization on 127.0.0.1:8080 and path 
	Launching a browser at: https://accounts.spotify.com/authorize?client_id=86e72e3fb91149d395088fdd0234f44d&redirect_uri=http:%2F%2F127.0.0.1:8080&scope=user-read-private%20user-read-email%20user-follow-read%20user-library-read&show_dialog=true&response_type=token&state=987
	Trying to launch browser candidate: firefox
[ Info: Waiting for 15 seconds
```

A browser should pop up asking you to authorize Spotify.jl to use your data. If a browser does not pop up (development is still working out some kinks) then visit the link after the "Launching a browser at: ______" part to manually bring up the authorization page.

After that you will see a message like

```Julia
Implicit grant token expires at 2021-11-09T15:10:49.984 - closing server
┌ Warning: Current scope not valid, exiting call: user-library-read
└ @ Spotify ~/.julia/packages/Spotify/o3kBp/src/util/utilities.jl:19
()
```

You can ignore this and run your commands freely.

