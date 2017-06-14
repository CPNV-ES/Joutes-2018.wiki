## What is gulp
[Gulp](http://gulpjs.com/) is a tool for manage Js file, we use it to minifie js and store files in the same location

## Gulpfile.js
A gulpfile.js exist in the racine of the project, it contains all files who minifie. This files are store in "/resssources/assets/js/custom".

## Use gulp
To use gulp, access to you server by ssh, go to your project foler. You can use 
```
gulp --production
```
to launch the minifcation of the files define in your gulpfile.js.
After this a "all.js" file is create on "/public/js/all.js" and include in the layout file.