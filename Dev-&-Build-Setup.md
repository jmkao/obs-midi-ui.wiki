# Setting up a build environment

### Install the dependencies
```bash
npm install
```

### Start the Electron app in development mode (hot-code reloading, error reporting, etc.)
```bash
quasar dev -m electron
```

### Start the SPA app in development mode (hot-code reloading, error reporting, etc.)
```bash
quasar dev -m electron
```

### Build Electron into `dist/electron`
```bash
quasar build -m electron
```
This will build Windows, Mac, and Linux versions on x64 and arm64 by default. Additional architecture/platform combinations can be added by editing `quasar.conf.js`

### Build SPA web pages into `dist/spa`
```bash
quasar build
```

### Lint the files
```bash
npm run lint
```