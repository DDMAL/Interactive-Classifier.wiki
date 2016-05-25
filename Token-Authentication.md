The Interactive Classifier must maintain a `runjob.working_user_expiry` Rodan token throughout its lifetime.  These tokens must be 'acquired' at least every 15 seconds or they become invalidated.  To acquire a token, a client must `POST` to the server endpoint `http://<rodan-server-url>/interactive/<runjob-uuid>/acquire/`.

By default, the Rodan Client will poll the server to maintain the token.  However, this process will be interrupted if the Rodan Client closes, crashes, or freezes.  This is a problem because the Interactive Classifier can take longer than 15 seconds to load and usually freezes the Rodan Client until the load is complete.

To circumvent this problem, the Interactive Classifier has a class called `Authenticator`.  This class polls the 'acquire' endpoint to maintain the token.  Thus, if the Rodan Client stops for any reason, the Interactive Classifier will not lose its server authentication.

If the token becomes invalidated, `Authenticator` will acquire a new token and store the new "Working URL".  The Working URL is the official URL of the interactive portion of a Rodan Interactive job.

When interactive classification is complete, the Interactive Classifier sends a `POST` request to the Working URL.  This request contains any changed glyphs and lets the server know that the user is done working on the interactive portion of the job.