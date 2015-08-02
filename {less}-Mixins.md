# Mixins

| Mixin  | Group |
| ------------- | ------------- | 
| **.transition ( @property, @duration, @ease)**  | *Transitions* |
| **.transform ( @transformProperties )** | *Transforms* |
| **.translate ( @x, @y )** | *Transforms* |
| **.translate-50** | *Transforms* |
| **.translate-50X** | *Transforms* |
| **.translate-50Y** | *Transforms* |
| **.place(@top,@right,@bottom,@left)** | *Positioning* |
| **.size(@width, @height)** | *Utils* |
| **.boxsizing(@property)** | *Utils* |
| **.ellipsis** | *Utils* |
| **.border(@size, @style, @col)** | *Utils* |
| **.clearfix** or **.cfix** | *Utils* |
| **.ratio_16-9** | *Utils* |
| **.ratio_4-3** | *Utils* |
| **.ratio_8-5** | *Utils* |
| **.ratio_3-2** | *Utils* |
| **.ratio_content** | *Utils* |

### Transitions
**.transition ( @property, @duration, @ease )**<br>
With this mixin you it's possible to set any transition properties, with a common duration and easing<br>
_Example_
```css
  .myClass {
      .transition( ~"background, color", 0.2s, ease-in-out );
  }
```

***

### Transforms
**.transform ( @transformProperties )**<br>
This mixin is useful to write all trasform you need to assign to your classes.<br> 
_Example_
```css
  .myClass {
      .transform( ~"translateY(-50%)" );
  }
```
#### Translation Mixins
**.translate ( @x, @y )** <br>
_Example_
```css
  .myClass {
      .translate ( -50%, -50% );
  }
```

**.translate-50** 
This mixin set a negative 50% translation for X and Y axis<br>
_Example_
```css
  .myClass {
      .translate-50;
  }
```

**.translate-50X** 
This mixin set a negative 50% translation for X axis<br>
_Example_
```css
  .myClass {
      .translate-50X;
  }
```

**.translate-50Y** 
This mixin set a negative 50% translation for Y axis<br>
_Example_
```css
  .myClass {
      .translate-50Y;
  }
```

***

### Ellipsis
**.ellipsis**<br>
_Example_
```css
  .myClass {
       width: 100%;
      .ellipsis;
  }
```

***

### Positionig

**.place(@top,@right,@bottom,@left)**<br>
This mixin set the value of **top**, **right**, **bottom** and **left**<br>
_Example_
```css
  .myClass {
       .place(10px,10px,10px,10px);
  }
```
**.ratio_X-X** and **.ratio_content**<br>
_**Responsive/fluid elements with fixed ratio**_<br>
With this mixins you can build responsive/fluid elements that scaling mantaining original ratio.

_Example_
```css
  .myClass {
       .ratio_16-9;
       .myClassInner {
            .ratio_content;
       }
  }
```

**Ratios:** *.ratio_16-9 , ratio_4-3 , ratio_8-5, ratio_3-2*


***


### Size
**.size(@width, @height)**<br>
This mixin set the value of **width** and **height**<br>
_Example_
```css
  .myClass {
       .size(100px, 200px)
  }
```
 
***

### Boxsizing
**.boxsizing(@property)**<br>
This mixin set the value of **boxsizing**<br>
_Example_
```css
 *,
 *:before, *:after {
      .boxsizing(~'border-box');
 }
```