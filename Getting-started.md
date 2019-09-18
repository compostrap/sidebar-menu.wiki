## Introduction

Simple and fast sidebar skeleton is build on Bootstrap. So you should be aware of how Bootstrap itself is used. The advantage is also knowledge of sass, npm, grunt.

## See the html template code

https://raw.githubusercontent.com/compostrap/sidebar-menu/master/demo.html

## Create sidebar menu

Create the menu afterwards:

```html
<!-- we can make such menus more below each other -->
<ul class="list list-unstyled list-bg-light mb-0"></ul>
```

Each menu item starts with:

```html
<ul class="list list-unstyled list-bg-light mb-0">

	<!-- menu item-->
	<li class="list-item"></li>
</ul>
```

Then I create a category heading in the item:

```html
<ul class="list list-unstyled list-bg-light mb-0">

	<!-- menu item-->
	<li class="list-item">

		<!-- menu title -->
		<p class="list-title text-uppercase">Menu title</p>
	</li>
</ul>
```

And now the menu itself:

```html
<ul class="list list-unstyled list-bg-light mb-0">

	<!-- menu item-->
	<li class="list-item">

		<!-- menu title -->
		<p class="list-title text-uppercase">Menu title</p>

		<!-- menu itself -->
		<ul class="list-unstyled">
			<li><a href="#" class="list-link">Item link</a></li>
			<li>
				<!-- the link-current class then marks the active item -->
				<a href="#" class="list-link link-current">Current item link</a>
			</li>
		</ul>
	</li>
</ul>
```

Then create a drop-down menu:

```html
<ul class="list list-unstyled list-bg-light mb-0">

	<!-- menu item-->
	<li class="list-item">

		<!-- menu title -->
		<p class="list-title text-uppercase">Menu title</p>

		<!-- menu itself -->
		<ul class="list-unstyled">
			<li><a href="#" class="list-link">Item link</a></li>
			<li>
				<!-- the link-arrow class then marks the drop-down menu -->
				<a href="#" class="list-link link-arrow link-current">

					<!-- we can add an icon -->
					<span class="list-icon"><i class="fas fa-tools"></i></span>Current item link
				</a>

				<!-- the list-hidden class is a hidden drop-down menu -->
				<ul class="list-unstyled list-hidden">
					<li><a href="#" class="list-link">Item link</a></li>
					<li><a href="#" class="list-link link-current">Current item link</a></li>
				</ul>
			</li>
		</ul>
	</li>
</ul>
```

