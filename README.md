# get.3xtr.im Frontend

## Run

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## Login

Open `login.html` and sign in with:

- **username:** `app`
- **password:** `123qweQWE!@#`

## Workspaces

- The first login creates a default workspace which cannot be deleted.
- Use the workspace switcher in the sidebar or account page to change, rename or delete workspaces.
- The sidebar shows the workspace switcher only when more than one workspace exists and it sits below the navigation list.
- On the account page, a dedicated "Add workspace" button (under Team management) allows creating additional workspaces. Creation and deletion require confirmation dialogs.
- Data is stored in `localStorage["app.state.v2"]`. Clear localStorage to reset.

## Tests & Lint

```bash
npm run lint
npm test
```
