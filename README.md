# Voxtop Examples

This repository contains example extensions for the [Voxtop App](https://www.voxtop.app).

The examples demonstrate different ways of building web applications that can be embedded into Voxtop.

## Available examples

### [html-js-basic](./html-js-basic)

Basic HTML and JavaScript examples with no framework or build step.

Includes examples for:

* phone integration
* speech-to-text integration

## Running examples

Each example is self-contained.

See the `README.md` inside an example directory for instructions on running it locally.

## Deploying examples

Where practical, examples include a minimal Cloudflare Wrangler configuration demonstrating how the application can be deployed using Cloudflare Workers.

For example:

```bash
cd html-js-basic
npx wrangler@latest deploy
```

The deployment configuration included with an example is intended as a starting point and does not contain Voxtop-specific Cloudflare infrastructure, domains, credentials, or account configuration.

You are also free to deploy these examples using another static hosting provider or application platform.

## Repository structure

Each example lives in its own directory:

```text
voxtop-examples/
├── html-js-basic/
├── ...
└── README.md
```

Future examples may use different runtimes and frameworks, such as Vue, React, or Cloudflare Workers. Each example will document its own development, build, and deployment requirements.

## License

This repository is licensed under the MIT License. You are free to use these examples in your own projects.
