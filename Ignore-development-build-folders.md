It is recommended to ignore the development build folders created by `Basset` for less issues between multiple people within same Git project.

To ignore the builds folder, run this from the root of your app.

**Windows**

    echo.public/builds/*>> .gitignore

**Linux**

    echo public/builds/* >> .gitignore

_Make sure you have an empty line at the end of your `.gitignore`, otherwise the rule won't be inserted correctly._

If you want to exclude production files, then add `!public/builds/*.css` and `!public/builds/*.js` to your `.gitignore`.