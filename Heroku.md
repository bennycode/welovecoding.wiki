## Debugging

- [View logs](https://devcenter.heroku.com/articles/logging#view-logs)

**Get real-time log stream**

```bash
heroku logs --app=welovecoding --source app --tail
```

**Get latest log**

```bash
heroku logs --app=welovecoding --tail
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