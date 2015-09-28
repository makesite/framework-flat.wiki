# Building a Simple Blog

## Minimal router

```php
include 'dispatch.php';

dispatch('view_', _GET());

function _debug_log($str) { }

function view_debug() {
	echo 'Hello world';
	exit;
}

echo "Not found!";
```

Now, point your browser to `/debug` and you shall see your message.
Point anywhere else, and you shall see the "Not found!" message.

> Note: if you do not wish to invoke the browser, but prefer to work
> form CLI, change the dispatch line to:
> ```php
> dispatch('view_', _CLI());
> ```
> And run your script with `php script.php debug`

So, let's see what happened here. 

```php
function _debug_log($str) { }
```

First of all, let's deal with the `_debug_log` thingy to get it out of our way.
As mentioned a zillion times, the framework is extremely modular, and each 
module relies **only** on core php, and never other modules (with obvious
exceptions). That means, that there's no common interface, or base class or
what-have-you, for all the modules to use.

Instead, they all rely on a very simple convetion, which will be explained
shortly. The most important part of the convention is the assumption that
the `_debug_log($str)` function is defined (by you). They all use it to print 
some brief debug messages.

Thus, declare `_debug_log` function and do whatever you want with the
message. Discard it, `echo` it, keep it for later (the most sensible option,
really, as we'll see later).

OK, with that out of the way, let's examine the interesting part.

```php
dispatch('view_', _GET());

function view_debug() {
	echo 'Hello world';
	exit;
}
```

Here, we call the `dispatch` function to route our request to a
function. The `_GET()` function call is part of helper functions,
provided by `dispatch.php` that return an array representation of
the current HTTP request.

 helper| it contains
-------|------------------------
$argv  | URI path split by '/'
_GET() | Merged $argv + $_GET()
_POST()|
_REST()|
_CLI() | Command line arguments

So, in our case, when you point your browser to `/debug`, `_GET()`
will return `array('debug')`.

We then feed it to `dispatch`, along with our preffered function prefix.
And then, it simply calls first argument of the passed array with
the prefix added, i.e. `'view_' + 'debug'` => `view_debug()`.

>** SECURITY WARNING **
>
>You have to be extra careful here. The security implication here is that
>the attacker can potentially call any php function with any arguments
>this way. For example, `dispatch('', _GET())` would allow easy access
>to any php function in form of `GET /func/arg1/arg2` HTTP request.
>
>Choose your prefix carefuly and don't reuse it elsewhere.
>
>** END OF WARNING **

The full signature for `dispatch()` is

```php
dispatch($singular_prefix, $ARRAY, $directory, $multi_prefix, $cycler, $moreOptions, $evenMore)
```

And it's actually quite configurable. There's also it's brother `cdispatch()` which
calls object methods instead of global functions, which, I guess, is more usable
in a truly MVC approach. But more on that later. 

As you can see, this system is both flexible (you can be picky on the rules
of what goes where) and easy (to add new "controllers" you just define
new functions).

## Model

Start with a new file called `models/post.php`:

```php
<?php
class Post extends ORM_Model {
	public $id;
	public $title;
	public $body;
}
?>
```

Now, add those lines to `index.php`:

```diff
<?php

+define('APP_DIR', '.');

+include 'db.orm.php';
include 'dispatch.php';

+include 'models/post.php';

dispatch('view_', _GET());
//rest of the file...
```

Again, the `define APP_DIR` part is part of the minimal convention explained
earlier. Modules that might need to `require` or `include` other modules
prefer to know where from, and expect `APP_DIR` to be defined (by you).

Next, we include `db.orm.php`, our ORM module.

Lastly, we include the module file itself. This might surprise you, as
you were probably expecting some kind of auto-loading to kick in. No,
in fact, I would advice strongly against any kind of autoloading ever.
Seriously. However, for lazy out there, you can ofcourse do
`ORM::loadModels('models/');`.

## Playing with the model

Let's adjust our `view_debug` function and see how our model is defined.

```php
view_debug() {
	$map = ORM::Map('Post');
	print_r($map);
	exit;
}
```

You'll see the auto-generated SQL definitions for the model properties. Likely,
all `TEXT`. That's not particularly useful, so we'll have to re-define them,
like this:

```php
<?php
class Post extends ORM_Model {
	public $id;
	public $title;
	public $body;
	
	static $_sql = array(
		'id' => 'PRIMARY KEY AUTO_INCREMENT',
		'title' => 'VARCHAR(1024)',
		'body' => 'TEXT',
	);
}
?>
```

As soon as ORM module sees the `$_sql` static property, it stops it's 
auto-generation and uses that instead. So you should really define all your
fields there.

>Note: subclassed objects compound their `$_sql` properties into one,
>in natural inheritance order, which is rather unconventional from PHP's
>standpoint. For example:
>```php
>class A {
>	static $_sql = array(
>		'foo' => 'INT(9)',
>		'bar' => 'TEXT',
>	);
>}
>class B extends A {
>	static $_sql = array(
>		'bar' => 'VARCHAR(1024)',
>		'baz' => 'TIMESTAMP',
>	);
>}
>```
>results in the following mapping for `B`:
>```php
>	'foo' => 'INT(9)',
>	'bar' => 'VARCHAR(1024)',
>	'baz' => 'TIMESTAMP',
>```
>This is done so that subclassing would actually work "as expected"!
></aside>

Now that we have a proper mapping, let's actually create our tables!

Just call `ORM::Sync('Post`);` once. Let's see if it worked:

```sql
> SELECT * FROM t1_posts;
```

Welp, here we go.

The downside is ofcourse the need to write out everything by hand.
The upside is that there's no magic happening behind your back,
and you control each field directly (the definition is passed
to the database as is).

## Basic ORM CRUD

The basic ORM operations are then can be done like this:

To create a new object, you do:

```php
$post = new Post();
//$post->id is NULL
$post->title = "blah";
$post->body = "meh";
$post->save();
//$post->id is INT
```

To fetch an existing object, you do:

```php
$post = ORM::Model('Post', 1); //where 1 is `id`
$post->body = "This is my first post!";
$post->save();
```

>Note:
>If you want to specify which fields exactly should be saved
>to the database, pass them as an argument to save, i.e.
>```
>$post->save(array('title','body'));
>```

To delete one, simply call delete:

```php
$post = ORM::Model('Post', 1);
$post->delete();
```

>An `onDelete()` method will be called before the object is deleted.
>However, you can't "return false" to cancel the deletion from there.

Armed with this knowledge, let's create a special debug view:

```php
view_reinstall() {
	_debug_log("Reinstalling everything!");
	ORM::Sync('Post'); // sync table to new schema
	ORM::FixClear('Post'); // wipe table
	
	$post1 = new Post();
	$post1->title = "First post";
	$post1->body = "";
	$post1->save();
	
	$post2 = new Post();
	$post1->title = "Second post";
	$post1->body = "";
	$post2->save();
	//yeah, there *is* a better way, namely the
	// `FixInsert($array)` function, but I want 
	// to be explicit for now.
	exit;
}
```

Point your browser to `/reinstall` and you should have
your table populated with the fixtures.

## Writing the Blog, iteration 1

Let's add two new views, which will be used to display the actual
content to our users (in glorious plain text).

```php
function view_post($id = null) {
	if (!$id) return false;
	$post = ORM::Model('Post', $id);
	if (!$post) return false;

	header("Content-type: text/plain");	
	print_r($post);
	return true; 
}

function view_posts() {
	$posts = ORM::Collection('Post');

	header("Content-type: text/plain");
	foreach ($posts as $post) {
		print_r($post);
	}
	return true; 
}
```

We shall also rewrite our `dispatch` like this:

```php
$found = dispatch('view_', _GET());
if (!$found) _view_404();
```

And we should replace all calls to `exit()` and actually
return something from our functions (the result is 
assigned to the `$found` variable, and we use this
to quickly determine if we shall actually display a 404
error message instead.

```php
function _view_404() {
	header("Content-type: text/plain");
	echo "Sorry, can't find ". $_SERVER['NODE_URI'];
	return true;
}
```

With all that in place, those things should happen:

- Visiting the `/garbl` or any non-existing controller
  returns an error message.
- Visiting `/posts` returns a list of all posts.
- Visiting `/post/{ID}` returns a specific post, by numeric id.
- And `/post` and `/post/{WRONG_ID}` still result in 404.

# Adding the html template

At this point, you can add any templating engine you want
and just assign the proper values from your objects to whatever.

The framework's templating engine is DOMtempl[1]. It's worth
learning on it's own, but for now, let's just use this template
I prepare. It should be quite easy to understand too.
```html
<html>
<head>
</head>
<body>
	<h1 data-var="/article.title">Hello!</h1>
	<pre data-var="/article.body">
		This is where I rant.
	</pre>
	<ul data-when="/posts">
		<li data-each="/posts"><a data-var="title">Post</a></li>
	</ul>
</body>
</html>
```

With DOMtempl, some kind of wrapper function (or class!) proves
to be useful (trust me on this one), so let's write one:

```php
function html_page() {
	$l = new DOMtempl('blog.html');

	_debug_log(print_r($l->vars, 1));

	$l->assign('posts', false);

	return $l;
}
```

Here we create a DOMtempl object from our template, and 
reset the default value of 'posts' to false, effectively 
hiding the `<ul>` list.

Finally, let's use this in our controllers:

```php
function view_post($id = null) {
	if (!$id) return false;
	$post = ORM::Model('Post', $id);
	if (!$post) return false;

	$view->assign('article', $post);
	$view->out();
	return true; 
}

function view_posts() {
	$posts = ORM::Collection('Post');

	$view = html_page();

	$view->assign('posts', $posts);
	$view->out();
	return true; 
}
```

So here we are. Navigate to your `/posts` or `/post/1` pages and see
everything in action.

Oh, and we should probably update the 404 page too:

```php
function _view_404() {
	$view = html_page();

	$view->assign('article', array(
		'title' => 'Error 404',
		'body' => "Sorry, can't find ". $_SERVER['NODE_URI'],
	));
	$view->out();
	return true;
}
```

To be continued...