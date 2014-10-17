It is recommended to ignore the development build folders created by `Basset` for less issues between multiple people within same Git project.

A recommended `.gitignore` (placed in `public/builds`) will look like this:

~~~
*
!.gitignore
!*.css
!*.js
~~~

This will ignore all development builds, but keep production ready files.