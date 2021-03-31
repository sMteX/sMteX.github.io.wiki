Ok, this will be a bit long, but I hope it's interesting 😄 

## What's this `[...nextauth].ts` file?
Even the name itself is a bit weird, right? I didn't think that myself, that's what NextAuth.js documentation requires (will shorten to NA from now on). And it's kind of interesting, it leverages dynamic routing in Next.js.

Next.js automatically generates Routes to your component (in the sense that they represent pages) based on file structure. So 
```
pages
|--users
    |- index.ts
    |-- [id]
          |- index.ts
          |- edit.ts
```
should in my understanding generate following paths:
1. `/users` => /pages/users/index.ts
2. `/users/[id]` => /pages/users/[id]/index.ts
3. `/users/[id]/edit` => /pages/users/[id]/edit.ts

where `id` is some parameter. We already kinda use this (hence why `localhost:3000/api/graphql` ends in `/pages/api/graphql.ts`). 

Turns out, there is one more special case for these parameters, when you name the file `[...something].ts`, it will match _ALL_ routes and even _subroutes_ in that path. So having a file `pages/users/[...anything].ts` will capture paths `/users`, but also `/users/1`, `/users/1/edit`, `/users/1/comments/2/edit` etc. These parameters (in last case it's `1, comments, 2, edit`) are then captured in a query parameter called `anything`.

And this is the magic NA uses - it kinda "reacts" to all requests coming to `/api/auth` (and anything after it), so e.g. `/api/auth/login`, `/api/auth/logout`, but also `/api/auth/callback/auth0`, `/api/auth/callback/credentials` etc.

## The Code
Let's look at the code then. At "high level", first we define some options for NA, and after that we define a _handler_, a function that handles requests and responses, and that is exported.

If you take a look at NA docs, there's no such thing and they directly use NA function, but I needed to extend the behavior a bit, and since `[...nextauth].ts` captures all requests going there, I couldn't use a different file for it.

### The options
The options object is where the magic kind of happens.
#### Providers
First, you define your providers. Those are ways that you can use to log into the app. In our case, we configure Auth0 (with settings from `.env`) and then Credentials, which is basically a classic form with email and password.

With Credentials, you must provide an `authorize` function, which takes what the user entered into the form and return if it's a valid login or not. I'll come back to this a little later.

#### Session
Next, a small section with session settings. You can customize it more, but for us, the important thing is, that unfortunately thanks to Credentials being used, we cannot use normal session and instead we have to use JWT (JSON Web Tokens) as a means of keeping a user session. The session is therefore not persisted in the database and is instead saved in cookies I think.

#### Database/adapters
Next there are settings for database, which could either a `database` object, or you specify `adapter`. Adapter basically encapsules the connection to DB and provides some utility functions that NA uses (so you don't have to configure anything). It's got one tricky thing, which is this entity mapping. 

By default, NA expects entities named User, Account, Session etc. (because in the code, it like directly accesses `prisma.user...`), but we already had our own User... So I first tried renaming it to SeedrUser but that was kinda clunky.. Or I tried to join both entities together, but that came with its own problems I couldn't resolve. Eventually I found out you can override these "expected" entity names, so now when NA wants to access "their" users, it knows it's gotta go to `prisma.nextAuthUser` instead.

#### Pages
NA by default has generated pages for things like login (it generates a simple form based on what you filled into `providers`), logout, error etc., but you can override these too 😄 So here I said, that for login page, I want to use my own page in `/auth/signIn` (which is a URL path, which corresponds to `pages/auth/signIn.tsx`)

#### Callbacks
This is the most important part of the settings..... which is why I'll skip it for now and come back to it later 😁 

#### Events
Useful, yet not used feature are events, which are (there are more of them, I just didn't specify) async void functions that get called at certain times and are useful for logging for example.

### The handler
So, let's take a closer look at the `handler`. It's a function that takes Next.js request and response and does some magic to it. As I mentioned, the parameters to the path `/api/auth` (so basically _what comes after it_), gets saved into `request.query.nextauth`, which is an array.

When I mentioned I had to extend the functionality of the handler, this is where it happens. I had to implement a special logout to take care of _actually_ logging out of the external identity providers like Auth0. Because what happens is, that if you log in with Auth0, and then hit NA's logout, the default implementation only deletes your session. It's like you forget you were logged in, but Auth0 still remembers. So you "appear" logged out, but when you decide to log in again (and want to log in as a different Auth0 user), Auth0 says "hey, you're still logged in", and just redirects you back as logged in.

So after "normal" logout, I redirect to my custom `/api/auth/logout` route which basically sends a request to Auth0 Logout API and _actually_ logs you out (and after it, you get redirected back to Seedr). 

In case I'm not specifically reacting to `logout` path, I'm just forwarding to the default NA implementation of the request/response handler.

### Callbacks (for real now)
Well, the most important parts are callbacks, and those are functions called at key times, and you implement some custom and important logic for the whole authentication thing.

1. `signIn` callback receives a user, and you decide, if the given user can _actually_ log in (for example, his credentials are ok, but he doesn't have permissions, is banned or deactivated etc.)
2. `jwt` callback is useful for manipulation with JWT token. I use it to save the way _how_ the user logged in (this is important because it doesn't make sense to log out of Auth0.... if you were not even logged in with it).
3. `session` callback is useful to fetch additional info about the user. So in our case, we get the user email in the JWT token, and based on that I fetch the user, his available centers, current center, role etc. and return that (which gets eventually into the client)

## NextAuth.js flow
Let's now describe the "flow" of code in NA.

### Auth0 login (or likely any `oauth` type)
1. User wants to log in, goes to (or is redirected) `/auth/signIn` and clicks on "Login with Auth0" button
2. He gets redirected to Auth0 login page, where he logs in.
    2a. If his login is wrong on the Auth0 side, he likely doesn't even get through that login form.
3. If he goes through Auth0 login, he first goes into `signIn` callback. There we check, if the user exists in our application (based on email) and if he's active. 
    3a. If he doesn't exist, or is inactive, we actually _redirect to logout_ (because he's technically logged in Auth0 already) with an error message that eventually gets shown back on login page.
4. If he's ok, he first goes into `jwt` callback, where I persist the login type in the JWT token (so I know _what to logout from_ later).
5. Then he goes into `session` callback (well technically, there's always `jwt` before `session` callback, but I don't do anything useful in the subsequent `jwt` callbacks). In this callback, I receive the user email from the token, and fetch additional info about the user and return it to the client.

### Credentials login
This is very similar to Auth0 way, but the difference is the start. 
1. User wants to log in, goes again to `/auth/signIn` but fills in the email and password
2. When submitting the form, a POST request is made to (I think) `/api/auth/callbacks/credentials` and goes directly to our `authorize` callback, where you decide if he can log in (I'm checking for existence of the UserCredential record in DB (which contains pairs of email + password), if it's active and if the password actually matches). For security purposes, I'm not showing any details _what_'s wrong, just that you can't log in like this.
3. When everything is ok, the user is then passed once again into `signIn` callback and then it follows the previous Auth0 flow.

### Logout
Last but not least, how logging out works. As I already mentioned few times, when you call the `signOut` function, it sends a request to `/api/auth/signout`, which basically just deletes the session from DB (if available) and/or from cookies. Basically you "forget" you were logged in. But then I redirect to the custom `/api/auth/logout` which additionally logs you out of Auth0 and similar services, and subsequently redirect to the home page (which eventually redirects you to login anyway, since anonymous users can't access anything).

So it's kind of like..
1. `signOut()`
2. `/api/auth/signout` - deleting session
3. `/api/auth/logout`
4. Auth0 Logout API
5. `/`
6. `/auth/signIn`