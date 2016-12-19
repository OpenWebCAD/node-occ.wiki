#ShapeFactory Module (Work in progress)#

###ShapeFactory.makeBox()###
Creates a box shaped 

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
-----------

###ShapeFactory.makeCylinder()###
Creates a cylinder shaped 

**Parameters:**
- Vertical Cylinder by Radius and Height: r,h
- Ve
   // variation 2
      //  <[ <Origin[x,yz]>, <VZn[x,yz]>,<VXn[x,yz]>] <R:number> <H:number>
// variation 2
      //  <[ <Origin[x,yz]>, <VZn[x,yz]>,<VXn[x,yz]>] <R:number> <H:number>

 // variation 3 ( 2 points and a radius  )

![Cylinder](https://s19.postimg.org/awxcngrjn/Cylinder.jpg)

**Examples:**
```
occ.makeBox(10,10,10);
occ.makeBox((0,0,0),(10,10,10));
```

    //----------------------------------------------------------
    Nan::SetMethod(target,"makeBox",       ShapeFactory::makeBox);
    Nan::SetMethod(target,"makeCylinder",  ShapeFactory::makeCylinder);
    Nan::SetMethod(target,"makeCone",      ShapeFactory::makeCone);
    Nan::SetMethod(target,"makeSphere",    ShapeFactory::makeSphere);
    Nan::SetMethod(target,"makeTorus",     ShapeFactory::makeTorus);
    Nan::SetMethod(target,"makePrism",     ShapeFactory::makePrism);
    Nan::SetMethod(target,"makeThickSolid",ShapeFactory::makeThickSolid);
    Nan::SetMethod(target,"makeDraftAngle",ShapeFactory::makeDraftAngle);
    Nan::SetMethod(target,"makeFillet",    ShapeFactory::makeFillet);
    // target->Set(NanSymbol("makeChamfer")NanNew<FunctionTemplate>(ShapeFactory::makeDraftAngle);

 Nan::SetMethod(target,"makePlaneMirror",  Transformation::makePlaneMirror);

 

    // edges
    Nan::SetMethod(target,"makeLine",        Edge::static_createLine);
    Nan::SetMethod(target,"makeCircle",      Edge::static_createCircle);
    Nan::SetMethod(target,"makeArc3P",       Edge::static_createArc3P);

    


//xx Nan::SetMethod(target,"makeEdge",    ShapeFactory::makeEdge);

    Nan::SetMethod(target,"makeWire",    ShapeFactory::makeWire);
    Nan::SetMethod(target,"makeFace",    ShapeFactory::makeFace);

    Nan::SetMethod(target,"fuse",          ShapeFactory::fuse);
    Nan::SetMethod(target,"cut",           ShapeFactory::cut);
    Nan::SetMethod(target,"common",        ShapeFactory::common);
    Nan::SetMethod(target,"compound",      ShapeFactory::compound);

    Nan::SetMethod(target,"writeSTL",      writeSTL);
    Nan::SetMethod(target,"writeSTEP",     writeSTEP);
    Nan::SetMethod(target,"writeBREP",     writeBREP);
    Nan::SetMethod(target,"readSTEP",      readSTEP);
    Nan::SetMethod(target,"readBREP",      readBREP);
   // Vertex
    Nan::SetMethod(target,"makeVertex",        ShapeFactory::makeVertex);

    //xx Nan::SetMethod(target,"oceVersion",NanNew("0.13"));
    target->Set(Nan::New("oceVersion").ToLocalChecked(),  Nan::New("0.13").ToLocalChecked());
