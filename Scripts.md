## Scripts
Scripts are processed by gulp to pull in dependencies before compiling implementation code.
Gulp processes files in an intentional order, dependencies from node-modules or from _vendor folder, and config files from _components are processed into temporary files before concatenation
## Basic Script Pattern
````js
let templateApp=(()=>{
    let init=()=>{
        $(document).ready(function() {
           yourName();
        });
        document.fonts.ready.then(function () {
            yourSecondName();
        });
    },
    yourName=()=>{
      // LOGIC
    },
    yourSecondName=()=>{
      // LOGIC
    },
    ;
    init();
    return {};
})();
````
