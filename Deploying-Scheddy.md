> [!NOTE]
> Scheddy currently only supports VATUSA as a data backend. If you wish to use this software outside of VATUSA, it's easy to adapt - ping Tyler Donia on the vatsim.dev discord server and we can integrate your vACC/division's data backend with Scheddy's pluggable authentication system.

Scheddy is fairly easy to deploy, if you have a little bit of sysadmin experience. Give yourself around an hour to get Scheddy up and running for your facility.
If you have trouble, feel free to ping Tyler on the vatsim.dev discord server, or make a post in the Discussions tab. I'm happy to help :)

## Prerequisites

You must have a VPS (from AWS, GCloud, DigitalOcean, doesn't matter) running Linux of some kind.
Scheddy -CANNOT- be deployed on shared web hosting __of any kind__.
ZTL runs Scheddy in production on the cheapest EC2 VM available, and it works great. Scheddy is fairly lightweight, and does not need much!

On your VPS, you must have the following tooling installed:
- [bun](https://bun.sh) AND
- [NodeJS](https://nodejs.org/) (yes, both!)
- [Git](https://git-scm.com/)
- A reverse proxy of some kind (we like [Caddy](https://caddyserver.org), but [nginx](https://nginx.org/) will serve you well too)

You will also need a clean MySQL database.

## Step 1. Download the Scheddy source code

1. On your VPS, pull down Scheddy's source code with Git:

```bash
git clone https://github.com/ZTL-ARTCC/scheddy
```

2. Enter the newly created `scheddy` directory, and checkout the [latest version](https://github.com/ZTL-ARTCC/scheddy/releases/latest):

```bash
cd scheddy && git checkout v1.0.3 # As of 2024-11-23, but you should change this to the latest release from the link above
```

## Step 2. Configure Scheddy

Scheddy is configured with environment variables set at build time.

Create a .env file using [your favorite text-based editor](https://www.vim.org). Configure it according to [[Configuring Scheddy|Configuring Scheddy]], then come back here when you're done.

## Step 3. Build the production bundle

Before you can run Scheddy, you must build the source code into an optimized bundle. This will lock in the settings defined in step 2 - if you change them, you must re-run this step.

```bash
bun run build
```

This can take anywhere from 10-20s to upwards of 10 minutes, depending on how powerful your server is. Have patience. If it takes longer than about 15 minutes, you should stop it with ^C and make a Discussions post asking for help.

## Step 4. Run database migrations

Before starting scheddy, you must migrate the database. If you are updating, check the changelog for any manual migration that must be done!

```bash
bun db:migrate
```

This should respond with `[✓] migrations applied successfully!` if the process is successful.

## Step 5. Start Scheddy

The build process will have produced a `build/` folder. This contains the actual production "bundle".
Start the server:

```bash
node build/index.js
```

It will listen on port 3000 by default. If you want to change this, you can set the `PORT` environment variable *at runtime*- e.g. `PORT=3005 node build/index.js` will have it listen on port 3005.

It's highly encouraged that you either create a systemd unit for Scheddy or use something like pm2 to keep scheddy running even after you close your console session.

## Step 6. Configure your reverse proxy

Refer to the documentation for your reverse proxy on how to configure it. You don't need anything special - we like Caddy with a simple `reverse_proxy` config, but if you wish to use something else, nginx is a great choice, or Apache is a classic if you know how to use it already.

## Step 7. Log in

Log in, and you're good to go. Make sure to monitor the GitHub regularly for new versions and follow the instructions below to update whenever a new update becomes available. Scheddy is under active development, so it's important that you keep up to date.

## Updating Scheddy
Updating scheddy is fairly simple - check the changelog on Releases for any important information, then simply repeat the above steps, skipping the `git clone` but still running `git checkout`, and then restarting your Scheddy server through whatever mechanism you configured in Step 5.