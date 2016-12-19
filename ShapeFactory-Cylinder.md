###ShapeFactory.makeCylinder()###
Creates a cylinder 

**Parameters:**
- Vertical Cylinder by Radius and Height: r, h
- Vertical Cylinder by Origin point, Radius and Height: pt, r, h 
- Cylinder by 2 Points and Radius: pt1, pt2, r

![Cylinder](https://s19.postimg.org/awxcngrjn/Cylinder.jpg)

**Examples:**
```
occ.makeCylinder(3,10);
occ.makeCylinder((0,0,0),3,10);
occ.makeCylinder((0,0,0),(0,0,10),3);
```