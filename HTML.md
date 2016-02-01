##Custom Meta Tags
These tags are used to invoke certain UI elements or behaviour. As standard, they go within the `<head></head>` of a page's HTML.

If you're new to HTML, you can find more information [here](http://www.w3schools.com/tags/tag_meta.asp)

* uppertitle -- top screen text. Large and centred with underline

Example:
```html
<meta name="uppertitle" content="Example Text">
```
* uppersubtop -- top screen text. Small, centred towards the top of the screen in a box

Example:
```html
<meta name="uppersubtop" content="Example Text">
```

* uppersubleft -- top screen text. Medium size, left aligned underneath the title 

Example:
```html
<meta name="uppersubleft" content="Example Text">
```

* uppersubright -- top screen text. Medium size, right aligned underneath the title 

Example:
```html
<meta name="uppersubright" content="Example Text">
```

* uppersubbottom -- top screen text. Small size, centred towards the bottom of the top screen 

Example:
```html
<meta name="uppersubbottom" content="Example Text">
```

* upperlink -- top screen Flipnote.ppm or background image .nbf

Example:
```html
<meta name="upperlink" content="url/path/to/background.nbf">
```

* playcontrolbutton -- display Flipnote player UI (pause/play, speed, loop, etc)

Example:
```html
<meta name="playcontrolbutton" content>
```

* savebutton -- display a 'save' button that will prompt a .ppm download when tapped

Example:
```html
<meta name="savebutton" content="url/path/to/flipnote.nbf">
```