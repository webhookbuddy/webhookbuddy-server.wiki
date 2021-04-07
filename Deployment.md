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

## pgAdmin:

* Get DATABASE_URL
```
heroku config
```
DATABASE_URL format is: postgres://`{username}`:`{password}`@`{host}`:`{port}`/`{database}`

Specify these in the `Connection` (Host, Port, Maintenance database, Username) and `Advanced` (DB restriction) tabs. You will be prompted for password when you connect for the first time.

## Heroku PGSSLMODE

Starting April 1, 2021, our GraphQL server stopped connecting to Postgres with this error:

```
{
  "errors": [
    {
      "message": "no pg_hba.conf entry for host \"54.90.173.133\", user \"mgbdxutabfawwe\", database \"d7vd5i27bmm29\", SSL off",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "path": [
        "login"
      ],
      "extensions": {
        "code": "INTERNAL_SERVER_ERROR",
        "exception": {
          "length": 166,
          "name": "error",
          "severity": "FATAL",
          "code": "28000",
          "file": "auth.c",
          "line": "502",
          "routine": "ClientAuthentication"
        }
      }
    }
  ],
  "data": null
}
```

This was fixed by adding this environment variable in Heroku's settings:

```
PGSSLMODE      no-verify
```

Source: https://stackoverflow.com/a/66534008/188740