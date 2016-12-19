###ShapeFactory.makeBox()###
Creates a box 

**Parameters:**
- 3 numbers: dx,dy,dz
- 2 points:  p1,p2
- 1 point + 3 numbers: pt,dx,dy,dz //TODO   
- 1 object with { x: 1,y: 2,z: 3, dw:) //TODO   

![Box](https://s19.postimg.org/fhjj2eb8z/Box.jpg)

**Examples:**
```
occ.makeBox(10,10,10);
occ.makeBox((0,0,0),(10,10,10));
occ.makeBox((0,0,0),10,10,10);
occ.makeBox(----);
```