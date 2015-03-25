# USAGE
Here you can read all you need to about using boiler{LESS}

## How it works
**boiler{LESS}** is an useful less file for web projects setup. With this tool you can easly setup many basical CSS style rules and write quickly all your style customization.<br>
boiler{LESS} works as a boilerplate and as a framework with some useful utilities (less mixins and css classes) that you can use inside your projects.<br>
Using boiler{LESS} is very simple. We provide two different approachs: the all-in-one file and the singles files.<br> **Wanrning**: both of solutions use boilerLess-variables.less<br>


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



We provide two different kind of use:
* All-in-one file
* Separated file


First, include the right stylesheets in your document.<br>
You can use the all-in-one file (**boilerLess.less**) or the single files (**boilerLess-globals.css**, **boilerLess-custom.css**, **boilerLess-utilities.css**).

## All-In-One file
```html
<link rel="stylesheet" href="css/normalize.css">
<link rel="stylesheet" href="css/boilerLess.css">
```

## Single files

```html
<link rel="stylesheet" href="css/normalize.css">
<link rel="stylesheet" href="css/boilerLess-globals.css">
<link rel="stylesheet" href="css/boilerLess-custom.css">
<link rel="stylesheet" href="css/boilerLess-utilities.css">
```