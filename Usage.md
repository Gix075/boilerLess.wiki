# USAGE
Here you can read all you need to about using boiler{LESS}

### Installation
First, iclude the css files (that are the result of less compile) in your document

#### Single files solution

**WARNING**: include files using the follow correct order!

```html
<link rel="stylesheet" href="css/normalize.css">
<link rel="stylesheet" href="css/boilerLess-globals.css">
<link rel="stylesheet" href="css/boilerLess-custom.css">
<link rel="stylesheet" href="css/boilerLess-utilities.css">
```

#### All-In-One file solution

```html
<link rel="stylesheet" href="css/normalize.css">
<link rel="stylesheet" href="css/boilerLess.css">
```

## CUSTOMIZATION

place your style inside **boilerLess-custom.css**

## The package

The package contains LESS, CSS and more files for your projects as: 
* **jquery**
* **modernizr**
* **normalize**
* **bootstrap**
* **font awesome**

```html
   boilerLess/
      css/
          boilerLess.css
          boilerLess-globals.css
          boilerLess-custom.css
          boilerLess-utilities.css
          normalize.css
          ... [bootstrap and more]

      less/
          boilerLess.less
          boilerLess-globals.css
          boilerLess-custom.less
          boilerLess-utilities.less
          boilerLess-variables.less

      resources/... 
      js/... [jquery,bootstrap and more]

      index.html
      ...

```

First, include the right stylesheets in your document.<br>
You can use the all-in-one file (**boilerLess.less**) or the single files (**boilerLess-globals.css**, **boilerLess-custom.css**, **boilerLess-utilities.css**).



