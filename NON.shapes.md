From NON.shapes module you can create various geometry shapes. These shapes can be used in NON.graphics for drawing them and in NON.physics for creating fixtures.

### Line ###

Basic 2D line. Has x1, y1, x2 and y2 properties.

```ruby
line = NON.shapes.line 0, 0, 10, 10
```

### Polygon ###

Basic 2D polygon. Can be created from array of points

```ruby
polygon = NON.shapes.polygon [0, 0, 10, 10, 20, 20, 30, 30]
```

### Vector ###

Basic 2D point holder. Has x and y properties.

```ruby
vector = NON.shapes.vector 15, 15
```

### Rectangle ###

Basic 2D rectangle. Has x, y, width and height properties.

```ruby
rectangle = NON.shapes.rectangle 0, 0, 50, 30
```

### Circle ###

Basic 2D circle. Has x, y and radius properties.

```ruby
circle = NON.shapes.circle 40, 40, 60
```

### Ellipse ###

Basic 2D ellipse. Has x, y, width and height properties.

```ruby
ellipse = NON.shapes.ellipse 0, 0, 50, 30
```