#### It's easy, I promise.

---

Add a menu variable to the top of your file, and make a blank function. Also add some other one time variables.
```
var menu: Menu;

function myMenu() {
    let panel: Panel;
    let inputPanel: InputPanel;
    let textElement: TextElement;
}
```

---

Great, now you have the main construction of it down. Let's setup our menu. The `1` represents how many pages our menu will have. Pages are numbered `0 ->` which means. Page 1 is actually page 0.
```
menu = resource.menu_builder.createMenu(1)
```

---

Now we can start adding panels and items to our menu. So we use our menu to bring up lots of parameters and configurations in Visual Studio.

Simply type `menu.`


```
// - What page to add it to.
// - Where on an x scale of 0 - 30 should we start our panel.
// - Where on a y scale of 0 - 17 should we start our panel.
// - How wide, based on single units. Generally try 1 - 10ish
// - How tall, based on single units. Generally try 1 - 17ish
panel = menu.createPanel(0, 1, 1, 5, 5);
```

---

Modifying your panel. It's really easy just type `panel.` this will bring up a ton of options in Visual Studio.

![](http://i.imgur.com/js0Yri9.gifv)

```
panel.MainBackgroundColor(0, 0, 0, 175);
panel.Header = true;
textElement = panel.addText("MyPanel");
```

Starting to see a pattern yet?

---

When you finish messing around with the functions and designing. Load up your menu at the end by adding.

```
menu.DisableOverlays(true);
menu.Ready = true;
```

