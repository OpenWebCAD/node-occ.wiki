Welcome to the node-occ wiki!

## How to build node-occ##
Please select your favorite OS:

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0; text-align: center;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-fefd{color:#000000;vertical-align:top;text-align: center;}
</style>
<table class="tg">
  <tr>
    <td><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Mac"><img src="https://maxcdn.icons8.com/iOS7/PNG/100/Operating_Systems/mac_os_filled-100.png" title="MacOS" width="96"></a></th>
    <td class="tg-fefd"><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Windows"><img src="https://maxcdn.icons8.com/Color/PNG/96/Operating_Systems/windows8_copyrighted-96.png" title="Windows10" width="96"></a></th>
    <td class="tg-fefd"><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Ubuntu"><img src="https://maxcdn.icons8.com/Color/PNG/96/Operating_Systems/ubuntu-96.png" title="Ubuntu" width="96"></a>
</th>
  </tr>
  <tr>
    <td class="tg-fefd"><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Mac">Mac OS</a></td>
    <td class="tg-fefd"><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Windows">Windows</a></td>
    <td class="tg-fefd"><a href="https://github.com/erossignon/node-occ/wiki/Build-on-Ubuntu">Ubuntu</a></td>
  </tr>
</table>


### compiling occ on windows: 

#### pre-requistes:

* make sure you have at least Microsoft Visual Studio 2015 or Visual Studio Express installed.
* download and install CMAKE  http://www.cmake.org/download/
(the tutorial assumes that cmake is installed in c:\tools\cmake)
* install node-js 32 bits version 0.12 from [www.nodejs.org](http://nodejs.org/dist/v0.12.0/node-v0.12.0-x86.msi)
* start a CMD dos box with VisualStudio 32 bits environment set
* In the VisualStudio 32bis CMD box, execute the following script, to fetch, compile and install OpenCascade Libraries

````
cd c:\
git clone https://github.com/tpaviot/oce.git
cd oce
git checkout OCE-0.17.2
cd ..
# git submodule update --init --recursive
mkdir oce_build
cd    oce_build
c:\tools\cmake\bin\cmake  -D OCE_INSTALL_PREFIX:STRING='C:/OCE-0.17.2' -D OCE_DRAW:BOOLEAN=FALSE -D OCE_OCAF:BOOLEAN=FALSE -D  OCE_VISUALISATION:BOOLEAN=FALSE -D OCE_DISABLE_X11:BOOLEAN=TRUE -D OCE_USE_PCH:BOOLEAN=TRUE  ../oce
msbuild oce.sln /m
msbuild oce.sln /p:Configuration=Release /m
    
set VisualStudioVersion=14.0
msbuild INSTALL.vcxproj /p:Configuration=Release /m
````     
    
### compile node-occ

* In the VisualStudio 32bits CMD box, execute the following script

```
mkdir c:\projects
cd c:\projects
git clone https://github.com/erossignon/node-occ
cd node-occ  
SET CL=/Ic:\OCE-0.17.2\include\oce
SET LINK=/LIBPATH:c:\OCE-0.17.2\Win32\lib
PATH c:\OCE-0.17.2\Win32\bin;%PATH%
npm install 
```

* verify that node-occ is up and running by launching the tests

```
npm test 
```

* start the Node-occ web console:

```
cd c:\projects\node-occ\sample
node app.js
```

* visit http://localhost:3000 with Chrome or Firefox


