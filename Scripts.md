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