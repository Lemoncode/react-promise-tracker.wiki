# Running examples with a local version dev version of promise tracker

Right now this process is a bit cumbersome, we expect to update it in the future.

In order to test an example with the current local build cut:

- Generate a build on the root project:

```bash
npm run build
```

- Update the following section on the lib (root) project:

_./package.json_

```diff
-  "browser": "build/lib/index.js",
-  "main": "build/lib/index.js",
-  "types": "build/index.d.ts",
-  "module": "build/es/index.js",
-  "jsnext:main": "build/es/index.js",
+  "browser": "build/lib/index.js",
+  "main": "build/lib/index.js",
+  "types": "build/index.d.ts",
+  "module": "build/es/index.js",
+  "jsnext:main": "build/es/index.js",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Lemoncode/react-promise-tracker.git"
  },
```

- Now go to the example project 