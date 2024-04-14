### Work In Progress

There are a few things that you'll need to run the website locally.

1. NodeJS (^v20.xx.xx, recommend to install via [nvm](https://github.com/nvm-sh/nvm) or [nvs](https://github.com/jasongin/nvs))
2. PNPM (^v8.15.7, install via `npm i -g pnpm`, [pnpm.io](https://pnpm.io/installation))
3. A PostgreSQL Database (Free from [DigitalOcean](https://www.digitalocean.com/products/managed-databases-postgresql) using your [GitHub Students Developer Pack](https://education.github.com/pack), or run locally via the included docker-compose file)\
 If you don't know what a docker-compose is, you should use the DigitalOcean offering.
4. Discord Oauth Credentials (Someone, please help me with getting a guide for obtaining Discord Oauth Credentials)
5. Google Oauth Credentials ([Guide from Google](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid))

Once you've obtained all of the prerequisites above, you can continue with the following instructions.

1. Create and populate your `.env` file (see the [.env.example](/AP-Students/website/blob/main/.env.example) file for a template)\
   Git will automatically ignore this file and **not** upload it to GitHub, so it is safe to store secrets.\
   Please DO NOT share any secrets you generate for this project. If someone asks you for credentials for this project, direct them to this page.
2. Run `pnpm install`.
3. Run `pnpm dev`.
4. Profit.

If you need help, please contact a website co-lead or frontend co-lead on discord for assistance.