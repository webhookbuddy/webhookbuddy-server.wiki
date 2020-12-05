```
git push heroku master
```
Ensure JWT_SECRET is set in config
```
heroku config
```
If not, set it:
```
heroku config:set JWT_SECRET={strong secret}
```

View production:
```
heroku open
```

Connect to database with pgAdmin:
* Get DATABASE_URL
```
heroku config
```
DATABASE_URL format is: postgres://`{username}`:`{password}`@`{host}`:`{port}`/`{database}`

Specify these in the `Connection` (Host, Port, Maintenance database, Username) and `Advanced` (DB restriction) tabs. You will be prompted for password when you connect for the first time.
