<div align="center">
  <a href="https://github.com/perf-n-zen/api">
    <img src="https://avatars.githubusercontent.com/u/122456353?s=200&v=4" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">API Rest Full perf N Zen</h3>

  <p align="center">
    API qui permet de faire l'interface entre le front et la base de données du projet perf N Zen
  </p>
</div>

# Table of Contents
- [Table of Contents](#table-of-contents)
- [About the Project](#about-the-project)
  - [Built With](#built-with)
  - [deployment](#deployment)
- [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## ➤ About the Project
<!-- ecrire une description du projet -->
### Built With
* [NodeJS](https://nodejs.org/en/)
* [Express](https://expressjs.com/)
* [typescript](https://www.typescriptlang.org/)
* [prisma](https://www.prisma.io/)
* [PostgreSQL](https://www.postgresql.org/)
* [JWT](https://jwt.io/)
* [Jest](https://jestjs.io/)

### Deployment
<!-- deployer sur vercel en anglais avec le lien vers le site -->
Deployed on [Vercel](https://vercel.com/) at [https://api-perf-n-zen.vercel.app/](https://api-perf-n-zen.vercel.app/)

## ➤ Getting Started
<!-- expliquer comment lancer le projet en local -->
### Prerequisites
* npm
```sh
npm install npm@latest -g
```
* node
```sh
npm install node@latest -g
```

### Installation
1. Clone the repo
```sh
git clone https://github.com/perf-n-zen/api.git
```
2. Install NPM packages
```sh
npm install
```
3. Create a `.env` file and add the following variables
```env
DATABASE_URL="postgresql://<username>:<password>@<host>:<port>/<database>?schema=<schema>"
PORT=3000
ACCESS_TOKEN_SECRET=424XXXXXXXX
REFRESH_TOKEN_SECRET=424XXXXXXXX
```
4. Run the project
```sh
npm run dev
```

## ➤ Usage





## ➤ License
Distributed under the MIT License. See [LICENSE](LICENSE) for more information.