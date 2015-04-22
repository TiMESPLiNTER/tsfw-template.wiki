The aim of the template engine is that you can write interactive HTML without learn a new syntax.

## The template file

So have a look at a small sample template:

```html
<!doctype html>
<html>
	<head>
		<meta charset="utf-8">

		<title><tst:print var="site_title"></title>
	</head>
	<body>
		<h1><tst:print var="site_title"></h1>

		<tst:print var="site_content">

		<p><a href="{tst:print var='link'}">Visit example.com</a></p>
	</body>
</html>
```

As you can see there are HTML elements prefixed with the namespace `tst`. Those elements will be interpreted and replaced by the template engine.

The `tst:print` in the template above does just print out a variable  or object (by using the magic `__toString` method).

## The PHP part

In the PHP application where we like to render a template file like the one above we can then write this code:

```php
// Initiate a template engine instance
$templateEngine = new CmsTemplateEngine('tst');

// Print out the rendered template
print $templateEngine->getResultAsHtml('file.tpl.html', array(
	'site_title' => 'Hello world',
	'site_content' => '<p>This is just a small hello world template.</p>',
	'link' => 'http://example.com'
));
```

### The engine instance
The next step is to instantiate the template engine itselfs. The template engine needs a cache object (we already instantiated above) and a namespace (in the example above `tst`).

That's all your template engine is ready to render templates now.

### The actual rendering
By calling the method `TemplateEngine::getResultAsHtml` you're able to render a template file so that the tags with the given namespace (`tst` in this case) get interpreted. You get a string back which holds the rendered template.