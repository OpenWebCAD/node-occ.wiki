###ShapeFactory.makeCone() WORK IN PROGRESS###
Creates a cone

**Parameters:**
- 3 numbers: radius 1, radius 2, height
- 1 axis + 2 numbers: axis, angle (in radians), height // TODO
- 2 points + 2 numbers: ptBase, radiusBase, ptTop, radiusTop
- 1 point + 1 axis + number - half_angle (in radians) + number - height

![Box](https://s19.postimg.org/fhjj2eb8z/Box.jpg)

**Examples:**
```
occ.makeBox(10,10,10);
occ.makeBox((0,0,0),(10,10,10));
occ.makeBox((0,0,0),10,10,10);
occ.makeBox(----);
```