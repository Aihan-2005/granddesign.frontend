# GrandDesign Frontend

A Next.js storefront prototype for experimenting with page layouts and shared client state. The home and store routes read the same Zustand counter. The login and registration routes currently display placeholder screens.

## Run locally

From the repository root, use Node.js and npm:

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Visit `/store` to see the shared count, then compare `/login` with the storefront pages to see the two layout groups. To build and serve the production bundle, run `npm run build` followed by `npm start`.

## Where to make changes

| Area | Source |
| --- | --- |
| Storefront layout, home and store pages | [Store routes](src/app/%28store%29) |
| Standalone account screens | [Full-page routes](src/app/%28fullpage%29) |
| Counter state and actions | [Zustand store](src/zustand/store.js) |
| Shared navigation and footer | [Components](src/components) |

The prototype can be explored without a catalog service or account credentials. The API module is currently empty.

## License

The repository does not include an open-source license.
