---
slug: /config
title: Configuration
---

## Environment variables

You can configure the database at runtime using various environment variables:

- `JADE__CREDENTIALS__ADMIN__PASSWORD` -
  password for the admin user
  (default: `password`)
- `JADE__CREDENTIALS__ADMIN__USER` -
  username for the admin user
  (default: `admin`)
- `JADE__CREDENTIALS__READONLY__PASSWORD` -
  password for the readonly user
  (default: `password`)
- `JADE__CREDENTIALS__READONLY__USER` -
  username for the readonly user
  (default: `readonly`)
- `JADE__CREDENTIALS__READWRITE__PASSWORD` -
  password for the readwrite user
  (default: `password`)
- `JADE__CREDENTIALS__READWRITE__USER` -
  username for the readwrite user
  (default: `readwrite`)
- `JADE__SERVER__HOST` -
  host on which the database will listen
  (default: `0.0.0.0`)
- `JADE__SERVER__PORTS__S3` -
  port on which the database will listen
  (default: `40010`)
- `JADE__SERVER__PORTS__WEB` -
  port on which the web interface will be available
  (default: `40011`)
