-Updated to December 2025

# Supabase
The setup can be quick and painless, as long as everything is done correctly. I pretty much follow [the official docs for setup with docker](https://supabase.com/docs/guides/self-hosting/docker). These are bound to change over the years - as should this document. What it involves now is

- Install Docker (using [their official docs](https://docs.docker.com/engine/install/ubuntu/))
- Clone (the repo)[https://github.com/supabase/supabase]. I followed the "advanced" steps - only differences seem to be cloning less of what isn't needed.
- Copy the `docker` directory into your own project directory

> NB! that this means you have two copies of this! Probably good idea to _not_ start the docker container in the git repo - this will mess up passwords in the container you end up running.

- Write a `.env` file _in your new copy_. There is an example in the git repo - _do not rename this_, it will confuse you.
- The postgres password is the `psql` password of user `postgres`. You set it by switching to the UNIX user
```bash
sudo -ui postgres
```
, going into `psql`, and calling for
```sql
ALTER USER postgres WITH PASSWORD 'my_cool_new_password'
```
> NB! Once you run the container this is fixed in storage, and changing it is incredibly painful. Choose wisely, prepare for a world of hurt if you need to change.

> NB! Do _not_ use nordic characters in usernames and passwords. The internet is safest when using `ANSI` only.
- The rest is as simple as changing some variables to your hart's content.

Note the `reset.sh` file. Surprisingly readable - it's a thorough delete of the data in the instance and, well, reset to a brand new one. Useful, but note that it deletes `.env`. Backing it up is advisable, as it has multiple passwords that are nice not to lose.

# `nablaweb-vue`
Web hosting built websites is surprisingly painless. Running
```
npm run build
```
makes a `/dist` directory with static files. Using a separate user for this (to keep the node packages in one place) is probably for the best, though in the future it'd be nice to automate this so that the server doesn't need the full git repo, only the built website and whatever backend we use.

# Nginx
It seems we only point the supabase api domain at `localhost:8000`. This is pretty much just the `KONG_HTTP_PORT`. Pointing encrypted traffic at `KONG_HTTPS_PORT` is probably better but in our case only makes things more robust as `Euler` decodes TLS from the open web.

Writing error pages for server errors is nice. A dead supabase instance returns a `502` for instance - define this by a `error page 502 /whatever-your-error-page-is.html` and a `location whatever-your-error-page-is.html`.

For `nablaweb-vue` you simply set a root and an index, and that's pretty much it! This should be hit without issues - and error pages should be written therein, don't think there is a point to defining extra error pages here (unless the built website is somehow gone, which returns a `500`, but I'm not sure what sort of error could cause that).

# TODO:
- Figure out what user should own the git directory for both `supabase` and `nablaweb-vue`, and how to deploy `nablaweb-vue` in a pretty way