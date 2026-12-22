# use-pluggy-connect

> React hook to integrate Pluggy Connect.

[![NPM](https://img.shields.io/npm/v/use-pluggy-connect.svg)](https://www.npmjs.com/package/use-pluggy-connect) [![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)

## Install

```bash
npm install --save use-pluggy-connect
```

or

```bash
pnpm install --save use-pluggy-connect
```

or

```bash
yarn add use-pluggy-connect
```

or

```bash
bun install --save use-pluggy-connect
```

## Usage

Create a [connect token](https://docs.pluggy.ai/docs/authentication) in your backend and pass it to the hook. Never expose your `CLIENT_ID` and `CLIENT_SECRET` in the browser.

### React

```tsx
import usePluggyConnect from 'use-pluggy-connect'

type Props = { connectToken: string }

export default function PluggyConnectButton({ connectToken }: Props) {
  const { init, ready, error } = usePluggyConnect({
    connectToken,
    onSuccess: ({ item }) => console.log('Item connected', item.id),
    onError: (error) => console.error(error.message),
  })

  if (error) {
    return <div>Error: {error.message}</div>
  }

  return (
    <button onClick={init} disabled={!ready}>
      Connect account
    </button>
  )
}
```

### Next.js

Use the same component, with `'use client'` as the first line of the file.

## Start a new project

This repository does not ship example apps, so you always start from the current version of your framework.

With Vite:

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install use-pluggy-connect
```

With Next.js:

```bash
npx create-next-app@latest my-app
cd my-app
npm install use-pluggy-connect
```

Then add the component above and render it with a connect token from your backend.

### Prompt for AI coding agents

Paste this into your coding agent:

```text
Add Pluggy Connect to my React app using the `use-pluggy-connect` npm package.

1. If there is no app yet, scaffold one with the latest version of Vite
   (`npm create vite@latest`, template react-ts) or Next.js
   (`npx create-next-app@latest`). Do not pin older versions.
2. Install `use-pluggy-connect` with the package manager the project already uses.
3. Add a backend endpoint that creates the connect token. It calls
   POST https://api.pluggy.ai/auth with { clientId, clientSecret } to get an
   `apiKey`, then POST https://api.pluggy.ai/connect_token with the header
   `X-API-KEY: <apiKey>` and the body
   { options: { clientUserId: <id of the signed-in user> } }, and returns only
   the `accessToken` field. Take the user id from the session, not the request.
   Read PLUGGY_CLIENT_ID and PLUGGY_CLIENT_SECRET from server-side environment
   variables. Never send them to the browser or give them a VITE_ or
   NEXT_PUBLIC_ prefix. Require my app's own user authentication on the endpoint.
4. Create a PluggyConnectButton component that receives `connectToken` as a prop
   and calls usePluggyConnect({ connectToken, onSuccess, onError }), which returns
   { init, ready, error }. Open the widget with `init` on click and keep the
   button disabled until `ready` is true. In Next.js, start the file with 'use client'.
5. Fetch the token from my endpoint first, and render the component only once
   the token is available.
6. In onSuccess, send `item.id` to an authenticated endpoint in my backend.
   Do not trust that id: fetch GET https://api.pluggy.ai/items/<id> from the
   server and store it only if its `clientUserId` is the signed-in user's id.

Docs: https://docs.pluggy.ai
```

## Configurations

`usePluggyConnect` accepts all [`PluggyConnectProps`](https://github.com/pluggyai/pluggy-connect#configurations) from `pluggy-connect-sdk`. Notable options:

| Property | Description | Type | Default |
| -------- | ----------- | ---- | ------- |
| `connectToken` | Your Pluggy Connect token (required). | `string` | N/A |
| `connectorSortAlphabetically` | If set to `true`, connectors will be sorted alphabetically (A-Z) instead of by usage. | `boolean` | `false` |
| `onSuccess` | Called when an Item has been created/updated successfully. | `(data: { item: Item }) => void` | No op |
| `onError` | Called on errors. | `(error: { message: string }) => void` | No op |
| `onEvent` | Called for specific user interaction events. | `(payload: ConnectEventPayload) => void` | No op |

#### TODOS:

- [ ] Add tests
