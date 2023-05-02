## Main Resources

- Passport: https://www.passportjs.org/packages/passport-github2/
- Github Oauth Application: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app

## How to implement 

- Install passport `npm install passport-github2`
- Before starting coding, figure out your callback URL and Homepage URL
- Homepage URL is simple, it should be the endpoint you go to after a successful login
- Callback URL is where the call to github to authorize the user is made.
- A simple solution is pass port's provided sample code.
```
passport.use(new GitHubStrategy({
    clientID: GITHUB_CLIENT_ID,
    clientSecret: GITHUB_CLIENT_SECRET,
    callbackURL: "http:// PORT /auth/github/callback"
  },
  function(accessToken, refreshToken, profile, done) {
    User.findOrCreate({ githubId: profile.id }, function (err, user) {
      return done(err, user);
    });
  }
));
```
- Then you have to actually route this to something in our express app
```
app.get('/auth/github',
  passport.authenticate('github', { scope: [ 'user:email' ] }));

app.get('/auth/github/callback', 
  passport.authenticate('github', { failureRedirect: '/login' }),
  function(req, res) {
    // Successful authentication, redirect home.
    res.redirect('/');
  });
```
- This is a majority of the coding side, however we still need to handle things on Github
- While logged into Github, go to settings
- In the left sidebar, click  Developer settings.
- Click OAuth Apps.
- Click New OAuth App.
- It will ask for you URLS you set earlier
- To link the app to your code you must take the IDs, client and client secret. 
- These IDs only allow you to connect your code to the app, it cannot change the app or your github account.
- Still, beyond demostration purposes, it's best to put the two values in a `.env`
- If properly set up, you should be sent to a github page (one you did not make yourself) when using the /auth/github endpoint.