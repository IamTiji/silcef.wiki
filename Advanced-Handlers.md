## Context menus

When user right-clicks on a browser, they will expect some sort of menu to appear.
To implement that Silcef offers `setContextMenuHandler` method inside `SilcefBrowser`
instance. 

You need to implement two methods to implement a handler:
```java
browser.setContextMenuHandler(new ContextMenuHandler() {
    @Override
    void onContextMenu(ContextMenuItem[] contextMenu, CefRunContextMenuCallback callback) {
                
    }

    @Override
    void onDismiss() {

    }
}); 
```

`onContextMenu` is called whenever context menu is triggered, and it is signal for
you to display a context menu. `contextMenu` is array of `ContextMenuItem`, and 
each instance of context menu item describes an item on context menu. 

Inside of `ContextMenuItem` instance, there are seven fields describing the item.
| Field Name | Description |
|------------|-------------|
|`label`| Label of this item. It is just a plain text. You should use `styledLabel` instead. |
|`styledLabel` | Styled label, with the item's hotkey underlined. |
|`hotkey` | Hotkey of this item. Whenever this key is pressed, context menu should run this item and close. |
|`commandId` | Id of this item, used when notifying what action was chosen |
|`checked` | If this item is stateful, what state this is, garbage otherwise |
|`type`| Type of this item. |
|`submenu` | Sub-menu of this item, if it exists. `null` otherwise |

If user clicks on one of these items, you should call `callback.Continue(<commandId>)`.
Otherwise if user dismisses the context menu (by clicking outside of context menu, for 
example), you should call `callback.cancel()` to cancel the request.

When context menu is cancelled by browser, `onDismiss` is called. When this is called, 
you should remove context menu from the screen as that context menu is no longer valid.

## Permissions

Sometimes website requests permission so that they can make use more features. These 
permissions include access to geographical location, microphone, but something as niche
as DRM. 

You can get notified whenever permission is requested; you can do so by:
```java
browser.setPermissionHandler( <handler> );
```

There are four basic handlers that you can work with, or extend upon:
|Type|Implementation|
|-|-|
|`PermissionHandlers.denyAll`| Denys all permission requests. |
|`PermissionHandlers.acceptAll`| Accepts all permission requests. You should not generally use this. |
|`PermissionHandlers.ignoreAll`| Ignores all permission requests. It is mostly same as denying everything. |
|`PermissionHandlers.acceptBasic`| Accepts all permission requests that are accepted automatically on normal browsers. |

`PermissionHandlers.acceptBasic` is special, as it can also accept fallback. If the permission request is not accepted by this handler, fallback is used instead. 

You also can make your own handler. Handler is just an lambda consumes `PermissionRequest` 
instance. You can resolve the request inside the lambda, but you can also resolve it outside,
after the handler returned. To resolve the request, call: `permissionRequest.resolve(<result>)`.

#### Helper methods

`PermissionRequest` class has helper methods to get pre-formatted strings. 

For example, when `google.com` requests geolocation permission, they are as following:

|Method|Returned string|
|-|-|
|`getAsSingularSentence()`|"google.com wants to know your location"|
|`getRequestHeading()`|"google.com wants to:"|
|`getRequestingPermissionTexts()`|["Access your location"]|
|`getOrigin()`|"google.com"|
