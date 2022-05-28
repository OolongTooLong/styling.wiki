#### Gulp Tasks
The default ``gulp``  task is all you should need to use ins development, but ``scssProd`` should be used for production assets. Commands should be run in the root of the project. These tasks are also hooked up to NPM, using ``npm run`` instead of ``gulp``.

- ``gulp`` - Runs ``js``/``scss`` & watches for changes
- ``gulp js`` -  Bundles vendor & custom scripts
- ``gulp scss`` - Process styles with auto-prefixer & sourcemaps
- ``gulp scssProd`` - Minify styles
- ``gulp watchStyles`` - Watch the styles for changes
- ``gulp watchScripts`` - Watch the scripts for changes
- ``gulp dumpDatabase`` - Pulls a copy of the database

Some IDE's support UI's for these kinda of tasks, usually accessed by right clicking the ``gulpfile.js`` or ``package.json``