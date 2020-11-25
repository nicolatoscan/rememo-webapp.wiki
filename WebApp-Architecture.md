# WebApp Architecture
This project consists of a Vue.js Web Application written in Typescript following the official guidelines.

## Repository Structure
The repository is structured as follows:
 ```
.
├── public                  # Static files
│   └── ...
│
├── src                     # Vue application
│   ├── assets              # Static assets
│   ├── components          # Vue components
│   ├── helpers             # Utils functions used by the components
│   ├── models              # Definition of API DTO
│   ├── router              # Vue router
│   ├── style               # Common CSS rules
│   ├── view                # Application pages
|   ├── App.vue             # Vue root component
|   ├── config.ts           # Application configurations
|   └── ...                 # Other vue files
│
├── .env                    # Environment variables
├── .eslintrc.js            # Linting configuration
├── babel.config.js         # Babel configuration
├── LICENSE                 # LICENSE
├── package.json            # App configuration
├── README.md               # README.md
├── tsconfig.json           # Typescript configuration
└── vue.config.js           # Vue.js configuration
```

### Helpers
Helpers are common functions shared by the components.
The API helper wraps HTTPs calls ensuring the authentication with a Token.
The auth helper handles user login and stores the token.

### Models
Models define object structures used by the components and the APIs

### Services
Services are functions that manage the access to the API and retrieve the data needed by the components.

### Views
Views are the pages of the application rendered by the router according to the current url.

## Authentication
To authenticate users jwt are used. On a login or signup a token is retrieved from the API and is stored on the local storage for future APIs calls.

## CI
### Netlify
[![Netlify Status](https://api.netlify.com/api/v1/badges/7a5e41ee-fd64-4bef-9763-2099a7f22df6/deploy-status)](https://app.netlify.com/sites/affectionate-poitras-963187/deploys) <br>
Netlify is linked to the repository and builds and host the application on each commit at: https://rememo.nicolatoscan.dev/

## Environment
To run the application the following environment variables are needed:
* `VUE_APP_API_HOST`: api endpoint (ex: https://rememo-api.herokuapp.com/ )

## npm scripts
The application comes with several npm scripts:
* `npm run serve`: compiles and hot-reloads for development
* `npm run build`: compiles and minifies for production
* `npm run lint`: lint the code