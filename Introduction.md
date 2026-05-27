
# Introduction

When you are embedding a browser (or anything involving web technologies) in Minecraft, you would want some sort of library to help you out. Slicef is a great option. It has wider range of APIs available, and easier to use than traditional MCEF mod.

## Starting out
Suppose you made a screen class like this:
```java
public class DemoScreen extends Screen {
    public DemoScreen(Component title) {
        super(title);
    }
    
    protected void init() {
        super.init();
    }
}
```

And you want to embed a browser in there. To do that:

You first need to get an instance of a browser. You can do that by calling `getBrowser()`
```java
this.browser = Slicef.getBrowser("google.com", 300, 300);
```
Note that you should initiate the browser instance in constructor, and keep it for your screen instance's lifetime. (Unless you are allowing user to close and open new browser instances)

You should then get a wrapper widget of that browser. You can do that by:
```java
this.widget = new SlicefWidget(this.browser, 0 /* X */, 0 /* Y */);
```
This instance of the widget should also be initiated in constructor and kept for screen's lifetime.

Finally, in `init` method, you resize the widget to size of your choice.
```java
this.widget.resize(width, height)
```
You can always resize the browser, but note that resizing the browser is a very expensive task, and it shouldn't be called often.

## Getting various browser information

### Titles
If you are building a browser mod, you would want to get the title of the website that user is in. You can get that by accessing:
```java
browser.currentTitle
```

### Tooltips
Websites sometimes include small bits of text that are shown when the user hovers over an element. You can get an instance of `TooltipStatus` by accessing `currentTooltip` field in browser instance. You can then get what text is in the tooltip by calling `tooltip.getTooltipText()`. 

Note that the String returned by that method is nullable. You can check if that method will return null or not by calling `currentTooltip.isVisible()`. If that method returns `true`, it is guaranteed that tooltip text won't be null.

### Warnings
Slicef sometimes notices that the state of browser is weird (or some feature isn't implemented). In that case, Slicef gives a warning to let you know what can go wrong. You can get the list of warnings by `browser.getWarnings().allWarnings()`.

In the `Warning` record, there are three fields: `id`, `message`, `details`.

`id` is a string that is unique to that type of warning. 

`message` is short, human-friendly explanation of warning.

`details` is longer explanation of warning. It won't be so intuitive without `message` though, so always make sure to include shorter explanation when showing list of warnings to user.

Here is a list of warnings that you might get:

| ID | Explanation |
|--|--|
| `slicef_software_fallback` | CEF chose to fallback to software rendering instead of hardware accelerated rendering. |
| `slicef_unsupported_platform` | Slicef doesn't support the platform that user is on right now. This can lead to buggy behavior. |
| `slicef_development` | You are using a development version of Slicef, which is not likely to be fully tested. |
| `slicef_fallback_language` | CEF doesn't support user's locale settings. This doesn't break anything, but browser will be presented in English. |
| `slicef_accelerated_paint_no_support` | Slicef (or CEF) doesn't support hardware accelerated rendering in user's platform. This also doesn't break anything, but it will make browser feel laggy to user |

When you want to reset all warnings that have been raised, you can call `browser.clearWarnings()` to reset all warnings to default state. Persistent warnings (like unsupported platform) won't be cleared.

## That's it!
That's everything that you need to know to make a basic browser. You can read detailed information either in JavaDoc or wiki page for specific feature.
