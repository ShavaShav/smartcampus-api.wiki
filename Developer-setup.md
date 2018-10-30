**Prerequisites**: Git (see [here](https://www.atlassian.com/git/tutorials/install-git) for help installing)

**Optional**: See ["Gitlab and SSH keys"](https://docs.gitlab.com/ee/ssh/) to set up authenticating to github via SSH instead of username/password.

Use your terminal or [Git Bash](https://gitforwindows.org/)(Windows) for running the commands in the wiki.

See [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) for a guide on how to make changes and submit them.

## 1. Install NodeJS
* MacOS/Linux: Recommended to use NVM (node version manager). Download and run install script:
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```
Restart terminal, then install node and set to use LTS version by default:
```
nvm install --lts
nvm use --lts
nvm alias default lts/*
```

* Windows: Download [NodeJS](https://nodejs.org/en/download/) and install.

***

Verify that you have node and npm (node package manager):
```
$ node -v
v8.11.1
$ npm -v
5.6.0
```

## 2. Clone project
```
git clone https://github.com/ShavaShav/smartcampus-api.git
cd smartcampus-api
```

## 3. Install Neo4J
See the [Database wiki page](https://gitlab.cs.uwindsor.ca/smart-campus/smartcampus-api/wikis/Database) for a instructions on setting up a local and/or remote Neo4J instance for development.

## 4. Create a Google+ API OAuth Client ID

1. See [this guide](https://chimpgroup.com/knowledgebase/google-plus-api-keys/) on creating a client id. We need `user.profile` and `user.email` permissions. 
1. You will need to add the app to the authorized engine and redirects: `localhost:3001`
1. Place the obtained google client ID in `.env`

You can use the same client id for `smartcampus-web`

## 5. Install dependencies
```
npm install
```
You can run `npm test` now to verify everything works.

## 6. Install database schema

With the Neo4J database started, run the following to set up the schema:
```
npm run schema
```

> To drop schema (useful for when you make changes to it):
> ```
> npm run schema -- drop
> ```

## 7. Start development server
```
npm start
```
Use `ctrl-c` to stop. 

To start a server that will restart when files change:
```
npm run dev
```

## 8. Making requests

Use curl/[Postman](https://www.getpostman.com/) to make requests to localhost:3001/api

```
curl http://localhost:3001/api/events
```

If you need authorization token (JWT), you will need to generate one somehow. I find the easiest way is to start up the front end, login with my uwin account (which calls Google+ API to authenticate), and use the returned JWT (in local storage) to make requests.

Another possibility would be to call the Google+ API yourself with your google token. Then call the smart campus API with the google token to get back the JWT.