Welcome to the Material-Drawer wiki!
make a material drawer for web
```html
<div class="header" id="headerq">
    <div class="rx_icon" id="rx_icon"></div>
    <div class="titleq" id="title">YOU TITLE HERE</div>
</div>
<div class="container">
    <div class="content">
      html content here
  </div>
</div>
    </div>
</div>
<div class="drawer" id="drawer">
    <div class="content">
        <div class="header">
            <div class="avatar"></div>
            <div class="text">
                <div class="field name"></div>
                <div class="field info"></div>
            </div>
        </div>
        html content here
    </div>
</div>
```
for add a item to drawer
```html
<ul class="menu">
            html content here
        </ul>
```
For Add a item
```html
<li class="item">YOU HTML CONTENT HERE</li>
```
For add a subheader
```html
<li class="item subheader">YOU HTML CONTENT HERE</li>
```
add a javascript code
```javascript
var drawer,
    drawerElem,
    iconElem;

    drawerElem = document.getElementById("drawer");
    iconElem = document.getElementById("rx_icon");
    drawer = new Drawer(drawerElem);
    drawer.setDrawerIcon(new DrawerIcon(iconElem));
```
You can use methods
```javascript
drawer.onOpenListener(function () {
        console.log("open");
    });
    drawer.onCloseListener(function () {
        console.log("close");
    });
    drawer.onMoveListener(function (x, percent, animation, duration) {
        console.log(x + " " + percent + " " + animation + " " + duration);
    });
    drawer.openDrawer();
    drawer.closeDrawer();
    drawer.toggleDrawer();
    drawer.isOpen(); /*This is boolean*/
    drawer.resetIconOnClick();
```
**Replace "html content here" with a html content**
don't forget add cdn
```html
<link rel="stylesheet" href='https://cdn.jsdelivr.net/gh/Gokhago/Material-Drawer@main/drawer.css'>
<script src='https://cdn.jsdelivr.net/gh/Gokhago/Material-Drawer@main/drawer.js'/>
```