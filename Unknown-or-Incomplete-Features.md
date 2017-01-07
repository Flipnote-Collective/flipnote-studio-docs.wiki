There are several features that haven't been completely reverse-engineered or discovered yet. The purpose of this page is to document our notes, should anyone else wish to investigate them.

## ugomenu features

### Checkbox and side-by-side menu items

Usefulness: ★★★

As seen here:

![special ugomenu layout](http://i.imgur.com/4hakZ9L.png)

This may be limited to just index.ugo, as of yet we're unsure 

### Bottom screen background

Usefulness: ★★☆

It appears that the bottom screen background can be set on ugomenus too, however we haven't got this to work yet. See the [section about them on the ugo format page](https://github.com/Flipnote-Collective/flipnote-studio-docs/wiki/.ugo-menu-format#type-5---unknown) for more details.

## HTML features

### Possible font size attributes

Usefulness: ★★☆

Junya Kondo's [blogpost](http://jkondo.hatenablog.com/entry/20100209/1265670891) about the Color Star Exchange (aka "Theme Shop") makes us wonder if the larger font used for top screen text is available within HTML pages. 

The headings in this image seem to suggest as much:

![sample of large heading font](http://cdn-ak.f.st-hatena.com/images/fotolife/j/jkondo/20100209/20100209075617.jpg)

## Misc

* If the user clicks a URL that ends with `.lst`, the client will actually try to fetch this and navigate the user to it. However, we've only ever got a "data could not be loaded" error when doing this. Usefulness: ★☆☆

* Is it possible to refresh a page without stacking up history? Usefulness: ★★★

* The `.info` extension seems to show up here and there. What is it used for? Usefulness: ★☆☆

--

![hatena staff looking confused](http://f.hatena.ne.jp/images/fotolife/a/ayakoya/20100326/20100326143018.jpg)
> *Looks like even the Flipnote Hatena staff had some trouble with all this*