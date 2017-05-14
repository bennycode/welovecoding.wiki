## 2017-05-14: Kickoff-Event

### Key decisions
- Building everything (backend + frontend) with [TypeScript](https://www.typescriptlang.org/) to support a homogeneous development environment.
- Using [React](https://facebook.github.io/react/) & [Redux](http://redux.js.org/) within the frontend, because both have widespread usage and they offer the possibility to create a web application and mobile applications (using [React Native](https://facebook.github.io/react-native/)) with the same toolchain. In the long run this will enable us to share business logic between platforms.
- Using [Express for Node](http://expressjs.com/) as backend framework because it's mature and supports useful middleware like [Passport](http://passportjs.org/) to provide authentication via OAuth providers like Facebook and Google. Passport also supports role-based authentication which is great when developing an admin panel.
- [Heroku](https://www.heroku.com/) became the hosting service of choice because of it's splendid support for Node.js.
- [Postgres](https://www.postgresql.org/) became the database of choice as Heroku integrates pretty well with it and provides auto-scaling.

### Actions taken
- Database dump of the currently existing [We Love Coding](http://welovecoding.com/) MySQL database has been extracted (2095 records).
- Initial [build setup](https://github.com/welovecoding/welovecoding) (for frontend & backend) was created.
- Continuous Deployment with Travis CI has been set up. Every merge to [master](https://github.com/welovecoding/welovecoding/tree/master) will cause a deploy to: https://welovecoding.herokuapp.com/
- [TODO's](https://github.com/welovecoding/welovecoding/projects/1) and [issues](https://github.com/welovecoding/welovecoding/issues) for project planning have been created.

### Next milestones
- Migrating the current MySQL database to Postgres
- Creating an admin interface to manage database records (Tom is setting up the object-relational mapping, Benny will work on authentication and admin authorization via Google API)