Views contain the main content on the page. Each view must have a unique name consisting of only characters valid in an id.

## Events

### Preload
If it is probable that a view will be shown in the immediate future, a `pc-view-preload` event is triggered. This event may contain an object of arguments to specify what should be loaded. On receiving a preload event, resources required to show the view should be loaded asynchronously in the background. The view may update any visible content, and may trigger notifications at this time.

### Before Show
Before a view is shown, a `pc-view-beforeshow` event is triggered on the view element. The event object contains the arguments that a view was called with, as an array. Calling `preventDefault()` on the event will cancel the transition to the view, and a `redirectTarget` specifying another view's identifier may optionally be set. If `redirectTarget` is set to `undefined`, it will be ignored, and no transition will occur. The view MAY update any visible content, or trigger notifications at this time. Resources may be loaded asynchronously, unless they were already loaded by a `pc-view-preload` event.

### After Shown
After the view is visible, a `pc-view-aftershow` event SHOULD be triggered on the view element.

### Before Hide

### After Hidden