# Personal Agents (Rakazo)

AI agents that chat, remember, run routines and use connected apps, with
[Rakazo](https://github.com/elie222/rakazo) v0.44.1 and a model of your choice.

## Layout

- `db`: PostgreSQL 17, private, with its own volume.
- `setup`: a job that runs before the application in every deployment. It applies
  database migrations as the database owner, creates the restricted login that the
  application uses, and creates the first account. Every step can run again.
- `api` and `worker`: the application. They share the `data` volume.
- `main`: the web server and the only public service.

All application processes run as the image's unprivileged user, UID 1000.

## Requirements

- An HTTPS site address, decided before the first deployment. Sign-in works only at
  that address.
- A Hakopod chat model in the same project and environment with a context of at least
  16,384 tokens, an API key from Anthropic or OpenRouter, or a provider that you add
  after signing in.

The engine adds the model connection to `api` and `worker` from the `model-source`
choice. A Hakopod model is connected with bindings, so its key never appears in the
configuration.

## Turned off in this preset

- Computers for agents (`SANDBOX_PROVIDER=none`) and access to people's own devices
  (`USER_DEVICES_ENABLED=false`).
- Public sign-up, email and product analytics.

## Credentials

- `owner-password`: password of the first account. Choose it yourself. Changing the
  secret later does not change the account.
- `encryption-key`: encrypts chats, memories, files and saved credentials. Keep it
  unchanged, and keep a copy outside the server, apart from the backups. Names, routine
  prompts and some other data are not encrypted, so protect the backups too.
- `session-secret`: signs sign-in sessions. Changing it signs everyone out.
- `screen-secret`: signs links between the web server and the API. It must differ from
  `session-secret`.
- `database-password`: the database owner, used by the setup job.
- `database-app-password`: the restricted login of the application. It must differ from
  `database-password`.
- `provider-key`: only with an API key as the model source.

## Sources

- https://github.com/elie222/rakazo/tree/a8377575f57d0f881803ca7944241062fc5d121f
- https://github.com/elie222/rakazo/blob/a8377575f57d0f881803ca7944241062fc5d121f/docs/self-host-kubernetes.md
