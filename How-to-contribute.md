Hi :)

Currently the application's code base is constantly changing. The best way the contribute is to write a comment at [**this issue #9**](https://github.com/GridSound/daw/issues/9) and we will see together what you can do.
A contribution is not necessary a pull request, you can contribute by proposing a changement in the UI etc.

To use the repo at your localhost you just have to do :
``` bash
$> mkdir gridsound
$> cd gridsound
$> git clone https://github.com/GridSound/webaudio-library.git
$> git clone git@github.com:you/daw.git
$> cd daw
$> make
```

The Makefile will call [_**UglifyJS**_](https://www.npmjs.com/package/uglify-js), [_**Sass**_](http://sass-lang.com/install) and [_**Handlebars**_](http://handlebarsjs.com/installation.html). If you need any help, please feel free to describe your problem in the issue linked above, see ya :)