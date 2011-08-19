## Notes, gotchas, tips, and tricks for deploying citizenry on [Heroku](http://heroku.com)

1. Does the SSL certificate path need to be set to something custom?
2. Using sql-based search until we can write a heroku-compatible sphinx module.
3. Adding pg gem for postgresql support
4. Hoptoad? Not sure if this is optional, how to disable if so.
5. Paperclip files need to be stored on external fileserver (we're using S3) -- should add code to detect ENV['S3_KEY']
5. Other things?