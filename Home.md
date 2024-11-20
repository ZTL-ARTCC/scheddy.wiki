Welcome to the scheddy wiki!

**Have you a need for a simple training session scheduling software that actually functions and understands the concept of timezones?**
Well, does the ZTL web team have a solution for you! Deploy scheddy on your ARTCC's cheapest available VPS and gone are your training woes!

*Note: software currently only works for VATUSA facilities. If someone else wants to use this, ping Tyler Donia (c 1710004) on the vatsim.dev discord server and we can make it work*

### Deployment

scheddy is written with sveltekit. This means you need a *linux VPS, with nodejs AND bun and a reverse proxy*, to run it. ZTL is running it on the cheapest available EC2 instance. The developers have gotten it working on the cheapest available DigitalOcean droplet too. It doesn't need much.
These instructions assume you know how to set up a ssl-terminating reverse proxy.
Bun is used to build the bundle. NodeJS is required to run the built bundle.
You'll need a MySQL database, and a vatsim oauth client.

1. Download the latest scheddy release from the main branch with `git clone https://github.com/ZTL-ARTCC/scheddy`
2. Install the dependencies with `bun i`
3. Create a .env file, following the template:
```bash
# Change this
DATABASE_URL="mysql://USERNAME:URL_ENCODED_PASSWORD@DATABASE_HOST:DATABASE_PORT/DATABASE_NAME"

# Change this to the site name. We use "Atlanta ARTCC"
PUBLIC_FACILITY_NAME="CHANGE_ME"
# Your VATUSA facility id (ZTL, ZAU, ZOB, etc)
VATUSA_FACILITY_ID="CHANGE_ME"

# don't change this
PUBLIC_VATSIM_OAUTH_BASE="https://auth.vatsim.net"
# CLIENT REDIRECT URL MUST BE https://your.scheddy.domain/callback
PUBLIC_VATSIM_OAUTH_CLIENT_ID="CHANGE_ME"
# THIS MUST BE CORRECT OR YOU'LL GET WEIRD AUTH ERRORS
PUBLIC_VATSIM_OAUTH_REDIRECT_URL="https://your.scheddy.domain/callback"
# THIS MUST BE CORRECT OR YOU'LL GET WEIRD AUTH ERRORS
VATSIM_OAUTH_CLIENT_SECRET="VTEgx73ZUfxkEZbKh90EmgCocjgqtke5BIMwykIi"

# don't change this
VATUSA_API_BASE="https://api.vatusa.net"
# We highly recommend using a read-only or staging key. No info will be written!
VATUSA_API_KEY="VATUSA_API_KEY_GOES_HERE"

# Change this according to your facility's training policies.
# Max # of days in advance students can book
MAX_BOOKING_AHEAD_DAYS=14

# This is required, use a reputable mail host
SMTP_HOST=mail.yourprovider.email
SMTP_PORT=465
SMTP_SECURE=true
SMTP_AUTH_USER=username
SMTP_AUTH_PASS=password
SMTP_EMAIL_FROM="Your Scheddy Server <your_scheddy@your.email>"

# DO NOT USE THIS VALUE
# GENERATE A NEW ONE, IT CAN BE ANYTHING
# Recommend using `openssl rand -hex 32`
API_MASTER_KEY="DO_NOT_USE_THIS_VALUE_NO_TRUST_US_CHANGE_IT_OR_BAD_THINGS_WILL_HAPPEN"

# Help make Scheddy better! Please leave this as-is so we get error reports.
# Personal information is anonymized.
# Don't want to send information? That's okay. Change this to your own sentry DSN or leave it blank
PUBLIC_SENTRY_DSN="https://0ae0831ed86b9209a84f801099715397@o4508266099703808.ingest.us.sentry.io/4508266101080064"
```
4. Run `bun run build`. This will take some time, but once done, it'll produce a `build/` folder. There may be some warnings - ignore them.
5. To start the server, `node build`. It will start listening on port 3000 (this can be changed with the `PORT` env var at runtime).
6. Setup your reverse proxy, and you're good to go! Have the WM log in to assign permissions to any other developers. WM, ATM, DATM, TA, and all training staff will have their roles autoassigned by VATUSA.

*Another note: Scheddy is still under active development. Check back often for updates, and to update simply `git pull` then `bun run build` and it will make you a new bundle.*

*Ideas? Feedback? Issues? GitHub Issues is your friend, we're always listening!*