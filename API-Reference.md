 > [Wiki](Home) ▸ **API Reference**

The starterkit has a number of custom functions to help aid theme development. The api file is located in the `inc/api.php` file within the theme directory.

<a name="sk_the_field" href="#sk_the_field">#</a><b>`sk_the_field( $field, $args )`</b>

_Parameters_

* `$field (string)`: the name of the field as created in the ACF admin.
* `$args (array)`: an array of options to dictate what should be rendered.
  * `id (number)`: the post id to check this field for.
  * `before (string)`: the html to appear before the field.
  * `after  (string)`: the html to appear after the field.
  * `filter (string)`: any filters to apply to the field.
  * `filter_args (array)`: an array of arguments to pass to the filter.
  * `sub_field (boolean)`: whether or not this field is a sub-field of a repeater.
  * `default (string)`: if the field is undefined, render the default. Default is an empty string.
  * `return (boolean)`: whether to return the value, or simply echo it. Default is false.
  * `debug (boolean)`: enables debug mode. Default is false.

A helper function for ACF's `get_field` function. This function checks to ensure the value of the given field exists, and then wraps it in html.