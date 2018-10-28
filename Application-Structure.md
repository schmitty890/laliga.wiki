## Application Structure
    .
    ├── build                                             # build folder is generated when gulp tasks run
    │   ├── css                                           # built css folder
    │   │   ├── styles.min.css                            # concatenated and minified css build (the css file used in our app)
    │   │   └── styles.min.css.map                        # minified css source map to map styles to correct stylesheets in console for easier debugging purposes
    │   └── js                                            # built js folder
    │       ├── app.js                                    # concatenated js build
    │       ├── app.min.js                                # concatenated and minified js build (the client side js used in our app)
    │       └── app.min.js.map                            # minified js source map to map back to correct file in the browser for easier debugging purposes
    ├── config                                            # config folder holds passport configuration
    │   └── passport.js                                   # passport user authentication middleware
    ├── controllers                                       # controllers folder holds application routes
    │   ├── api-routes.js                                 # routes for all our own api calls
    │   ├── auth-routes.js                                # routes for authenticated users
    │   └── html-routes.js                                # routes for all users
    ├── gulp-tasks                                        # gulp-tasks folder holds gulp serve file
    │   └── serve.js                                      # serve.js preforms scss and js concatenation and minification (converts scss to css and concats and minfies css and client js files and creates build folder and files)
    ├── models                                            # models folder holds our data models
    │   ├── User.js                                       # user model
    │   └── index.js                                      # export all models to be used throughout the app
    ├── public                                            # public folder holds images/client js/scss
    │   └── assets
    │       ├── images                                    # all images live here
    │       ├── js                                        # client side js folder
    │       │   ├── analytics                             # client side analytics scripts
    │       │   │   ├── digitalData.js
    │       │   │   └── digitalDataHelperFunctions.js
    │       │   ├── custom                                # client side custom js scripts
    │       │   │   ├── main.js
    │       │   │   └── modular-example.js
    │       │   ├── mobile-menu                           # client side mobile menu
    │       │   │   └── event-handlers.js
    │       │   └── template                              # client side js for website template
    │       │       ├── core.js
    │       │       ├── init.js
    │       │       └── jpreloader.js
    │       └── scss                                      # scss folder
    │           ├── partials                              # scss partials, partials are indicated with _
    │           │   ├── _404.scss                         # 404 not found page styles
    │           │   ├── _classes.scss                     # generic classes used across app
    │           │   ├── _default.scss                     # default styles used across app (provided from template)
    │           │   ├── _template.scss                    # template styles used across app (provided from template)
    │           │   └── _variables.scss                   # variables used across app
    │           └── styles.scss                           # read all partials into styles.scss
    ├── test                                              # unit tests
    │   ├── app.js
    │   └── models.js
    ├── views                                             # handlebar views
    │   ├── account                                       # account page views
    │   │   ├── forgot.handlebars
    │   │   ├── login.handlebars
    │   │   ├── profile.handlebars
    │   │   ├── reset.handlebars
    │   │   └── signup.handlebars
    │   ├── helpers                                       # handlebar helper functions
    │   │   └── momentFromTimeNow.js
    │   ├── layouts                                       # handlebar main template needed for file structure format
    │   │   └── main.handlebars
    │   ├── partials                                      # handlebar partials
    │   │   ├── footer.handlebars                         # handlebar footer template
    │   │   ├── header.handlebars                         # handlebar header template
    │   │   └── nav.handlebars                            # handlebar navigation template
    │   ├── 404.handlebars                                # handlebar 404 page
    │   └── index.handlebars                              # handlebar index page
    ├── .editorconfig                                     # editorconfig helps developers define and maintain consistent coding styles between different editors and IDEs
    ├── .eslintignore                                     # eslint ignores these folders/files
    ├── .eslintrc.js                                      # eslint to find errors in code prior to pushing branches
    ├── .gitignore                                        # specified intentionally untracked files to ignore
    ├── README.md                                         # this page
    ├── gulpfile.js                                       # gulpfile.js needed for gulp tasks
    ├── package.json                                      # specifics of npm packages and application
    └── server.js                                         # kickoff the app

Get up with Jason Schmitt if you want to know the environment variables for the ignored .env file - functionality will not work for api keys and secret creds without those.


## Tech Used

<b>Built with</b>
- [Node.js](https://nodejs.org/en/)
- [Mongo](https://www.npmjs.com/package/connect-mongo)
- [Express.js](https://www.npmjs.com/package/express)
- [Handlebars.js](https://www.npmjs.com/package/express-handlebars)
- [Lodash](https://lodash.com/)
- [Moment.js](https://momentjs.com/)
- [Bootstrap](https://getbootstrap.com/docs/3.3/)
- [mlab](https://mlab.com/)
- [Passport](http://www.passportjs.org/)
- [Gulp](https://gulpjs.com/)
- [Axios](https://www.npmjs.com/package/axios)
- [Slick.js](http://kenwheeler.github.io/slick/)
- HTML5, CSS3, SCSS, Javascript, and jQuery