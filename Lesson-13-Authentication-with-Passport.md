[Lesson Page](https://github.com/Code-the-Dream-School/node-express-course/wiki/Lesson-13-Authentication-with-Passport)

In lesson 13, we do more server side rendering, this time with a logon. The Passport package is used for the authentication pieces. It’s important to explain how Passport works: the concept of cookies, the concept of a session based on cookies, and the fact that, in this implementation, session information is stored in MongoDB.

Note the section at the end on cross site request forgery. It is important to discuss this, as there is no CSRF protection built into Express. The standard npm package for CSRF protection was recently withdrawn because of security exposures, so I created a replacement. Unfortunately it hasn’t had much use.