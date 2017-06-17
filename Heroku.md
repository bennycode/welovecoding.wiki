## Environment variables

**List all environment variables**

```bash
heroku run printenv --app welovecoding
```

**Copy Heroku config var to your local .env file**

```bash
heroku config:get CONFIG-VAR-NAME -s  >> .env
```