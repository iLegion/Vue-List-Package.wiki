# Vue List Package

## Properties:
> listType: **'ul' (default) | 'ol' | null**;

Default HTML list type. If listType does not match any of the types above, then the default value will be set.

See https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul and https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ol.

> header: **String | null (default)**;

Header for list.

> items: **Array | Object | null**;

If the `items` elements are Object, it must have the property 'name' or 'title' to display.

> emptyListMsg: **String | null**;

Contains a message that will be displayed when the item contains no items.

> styles: **Object | null**;

Styles object for list.

* > class: **'default' | 'bootstrap' (default)**;
* > listType: **String | null**;
* > colorActive: **'primary' (default) | 'secondary' | 'success' | 'danger'**;
