> I don't see good path to do this. Only hacks, f**ks, etc. So, i get one and i think it's best from all other shit-variants.

### Stage all that you need

Heroku have some production conception defence: you can't remotedly connect to prod-server, make `webpack; ./manage.py collectstatic` and expect that all was okey. No. All that you do with files was in you little scope. It's sync to prod-server files state only in one direction - from server to you. Server not see all you changes. It's see changes only from git.

### Webpack

Run it. Stage `webpack-stats.json` and all builded files. 

### Git
Now, when you stage ALL files that need to work, just `git push heroku`. You need to have remote `heroku` points to heroku app git repo.

This is all.