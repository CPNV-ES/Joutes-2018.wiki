## What is gulp
[Gulp](http://gulpjs.com/) is a tool to manage Js file, we use it to merge all of our javascript files into one.

## Gulpfile.js
You can find a `gulpfile.js` in the root directory. It contains the list of all the files we want to group.
```javascript
elixir((mix) => {
       mix.scripts([
            "custom/alert-popup.js",
            "custom/footer.js",
            "custom/form-validations.js",
            "custom/login-popup.js",
            "custom/select2.js",
            "custom/tables.js",
            "custom/tournament.schedule.open.js",
            "custom/page-return.js",
            "custom/score-edition.js",
            "custom/shiftMatch.js",
            "custom/import.js",
            "custom/close.pool.js",
            "custom/profileCreateformValidate.js",
            "custom/profileChangeFormValidate.js",
            "custom/teamCreate.js"    	
        ]);
});
```
If you wich to add another script to it, all you need to do is specifiy it in the gulpfile and place it in the `/resssources/assets/js/custom` folder.

## Usage
In your project directory run: `$ gulp` or `$ gulp --production`. They both merge the scripts in `public/js/all.js`.

Now all you need to do is include the all.js file in your layout.
