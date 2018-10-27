# Navigation Helper

The navigation helper is used to let you build nav menu. Those will let your users navigates throughout your site without you worrying about the `href` attribute of your links.

This helper is abstract and can only be use in a static way.

```
$viewData['nav'] = Navigation::createNav(array(
    'linkName' => 'controllerString::actionString'
));
```

The `'linkName'` is the text that will be printed show inside `<a>` tag while `controllerString` and `actionString` are the names of controllers and methods that should be called (like `admin::createUser`).\
You can write an empty string `''` or `null` value to make links to the home page (`default::default`).\
The navigation menu can be called in the template using `[nav]` statement being the index of `$viewdata`

The Navigation helper can also be use in redirection purposes.

```
Navigation::redirectTo('controllerString::actionString');
```