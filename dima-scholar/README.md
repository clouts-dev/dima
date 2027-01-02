# DIMA Scholar deployment folder

The production frontend archive is prepared separately as `DIMA-Scholar-ready.tar.gz`.

Upload that archive into this folder, commit it to `main`, then configure the Cloudflare Pages project:

- Project name: `dima-scholar`
- Repository: `clouts-dev/dima`
- Production branch: `main`
- Root directory: `/dima-scholar`
- Build command: `tar -xzf DIMA-Scholar-ready.tar.gz -C . && rm DIMA-Scholar-ready.tar.gz`
- Build output directory: `.`

Add `scholar.dima.name.ng` as the Pages custom domain only after the first successful deployment. Do not add a conflicting Worker route for the Scholar hostname.
