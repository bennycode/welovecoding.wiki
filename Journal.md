## 2017-07-09 Frontend (Week 9)

- Defined domains: http://localhost:8080/ (root) → http://localwelovecoding.com:8080/ (Virtual host) → https://welovecoding.herokuapp.com:80/ (Heroku domain) → http://wlc.rocks:80/ (Custom staging domain) → https://welovecoding.com:80/ (Custom production domain)

## 2017-07-02 Lazy Weekend (Week 8)

## 2017-06-25 Lazy Weekend (Week 7)

## 2017-06-18 Authentication scopes (Week 6)

- Created Google authentication scopes:
- https://developers.google.com/resources/api-libraries/documentation/plus/v1/java/latest/com/google/api/services/plus/PlusScopes.html
- https://developers.google.com/resources/api-libraries/documentation/youtube/v3/java/latest/com/google/api/services/youtube/YouTubeScopes.html

## 2017-06-11 Google Authentication (Week 5)
- Implemented login using Google OAuth

## 2017-06-04 Data Transfer Objects (Week 4)

### Actions taken
- Built user authentication
- Mocked legacy endpoint for categories

## 2017-05-28: Talking Postgres (Week 3)

### Actions taken
- Initial SQLite database setup using [Sequelize](http://docs.sequelizejs.com/) and [Passport](http://passportjs.org/) has been created

## 2017-05-21: Taking stock (Week 2)

### Actions taken
- Setup script for existing database (MySQL) has been created
- Existing database structure has been reverse engineered
- Entity Relationship Diagram (ERD) of existing MySQL schemata has been created
- Build scripts have been improved (including live reloading of backend & frontend components during development)

## 2017-05-14: Kickoff meeting (Week 1)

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