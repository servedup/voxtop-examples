# HTML + JavaScript Basic Example

A collection of basic HTML and JavaScript examples for integrating a web application with Voxtop.

## Examples

* `phone.html` — phone example
* `speechToText.html` — speech-to-text example

These files can be opened locally or hosted on any static web server.

## Running locally

You can use any local HTTP server.

For example, with Python:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080/phone.html
```

or:

```text
http://localhost:8080/speechToText.html
```

## Deploying to Cloudflare

This example includes a `wrangler.jsonc` configuration and can be deployed directly using Cloudflare Workers Static Assets.

No build step is required.

### 1. Install or run Wrangler

You can run Wrangler directly with `npx`:

```bash
npx wrangler@latest login
```

This will authenticate Wrangler with your Cloudflare account.

### 2. Preview locally with Cloudflare

From the `html-js-basic` directory:

```bash
npx wrangler@latest dev
```

Wrangler will start a local development server using the same static asset configuration that will be used when deploying.

### 3. Deploy

Run:

```bash
npx wrangler@latest deploy
```

Wrangler will create or update a Worker called:

```text
voxtop-html-js-basic
```

and upload the HTML and JavaScript files as static assets.

Cloudflare will provide a `workers.dev` URL for the deployment.

For example:

```text
https://voxtop-html-js-basic.<your-workers-subdomain>.workers.dev/phone.html
```

### Using your own Worker name

If you want to use a different name, edit:

```json
"name": "voxtop-html-js-basic"
```

in `wrangler.jsonc` before deploying.

## Custom domains

The example deliberately does not contain a custom domain.

A custom domain belongs to the person or organisation deploying the example, so it should normally be configured separately for your own Cloudflare account.

You can add a custom domain after deployment from:

**Cloudflare Dashboard → Workers & Pages → your Worker → Settings → Domains & Routes**

or add a Cloudflare Custom Domain to your own Wrangler configuration.

## Cloudflare configuration

The included `wrangler.jsonc` is intentionally minimal:

```jsonc
{
  "name": "voxtop-html-js-basic",
  "compatibility_date": "2026-09-01",
  "assets": {
    "directory": "."
  }
}
```

There are no Cloudflare account IDs, domain names, API tokens, or other private configuration values in this repository.
