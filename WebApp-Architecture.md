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