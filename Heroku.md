## Database

### Postgres

**Create database #1**

Note: `hobby-dev` is the name of the database plan (hobby means "free")

```bash
heroku addons:create heroku-postgresql:hobby-dev --app welovecoding
```

## Debugging

- [View logs](https://devcenter.heroku.com/articles/logging#view-logs)

**Get real-time log stream**

```bash
heroku logs --source app --tail --app=welovecoding
```

**Get latest log**

```bash
heroku logs --tail --app=welovecoding
```

**Get log files via bash**

```bash
heroku run bash --app=welovecoding
less ./.npm/_logs/2017-07-11T08_26_18_056Z-debug.log
```

## Environment variables

**List all environment variables**

```bash
heroku run printenv --app welovecoding
```

**Copy Heroku config var to your local .env file**

```bash
heroku config:get CONFIG-VAR-NAME -s  >> .env
```

## Scaling
- [Web Dyno Autoscaling](https://devcenter.heroku.com/articles/scaling#autoscaling)