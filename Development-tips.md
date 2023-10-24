## Server debugging

## Browser debugging

It's very useful to install the [Vue Devtools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) extension. Check out the instructions, it's pretty easy to use, and instead of just fighting your way through the debugger, you can see each component on the page, their properties, and data. Really helps pinpoint problems.

## Being a Database Superuser with the Local Filesystem Database.

When developing, sometimes you need to manually test a very specific case:

Make a file named `.env` in the project's root directory (on the same level as `src/`, not in `src/`):

```
LOCAL_FS_DB=on
```

By setting this environment variable you're changing the data is stored locally. Instead of storing data in Sqlite, it uses a local filesystem.
