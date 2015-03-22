# Mixins

| Mixin  | Desc |
| ------------- | ------------- | 
| **.transition ( @property, @duration, @style: ease-in-out )**  | **Transitions**<br>With this mixin you it's possible to set any transition properties, with a common duration and easing |
| **.transform ( @transformProperties )** | **Transforms** <br>This mixin is useful to write all trasform you need to assign to your classes  |

### Transitions
**.transition ( @property, @duration, @style: ease-in-out )**<br>
With this mixin you it's possible to set any transition properties, with a common duration and easing<br>
_Example_
```css
  .myClass {
      .transition( ~"background, color", 0.2s );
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