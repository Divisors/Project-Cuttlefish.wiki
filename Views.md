Views contain the main content on the page. Each view must have a unique name consisting of only characters valid in an id.

## Events

### Preload
<sup>See [[PCPreloadViewEvent|PCPreloadViewevent]]</sup>

If it is probable that a view will be shown in the immediate future, a `pc-view-preload` event is triggered. This event may contain an object of arguments to specify what should be loaded. On receiving a preload event, resources required to show the view should be loaded asynchronously in the background. The view may update any visible content, and may trigger notifications at this time.

### Before Show
<sup>See [[PCBeforeShowEvent|PCBeforeShowEvent]]</sup>

Before a view is shown, a `pc-view-beforeshow` event is triggered on the view element. The event object contains the arguments that a view was called with, as an array. Calling `preventDefault()` on the event will cancel the transition to the view, and a `redirectTarget` specifying another view's identifier may optionally be set. If `redirectTarget` is set to `undefined`, it will be ignored, and no transition will occur. The view MAY update any visible content, or trigger notifications at this time. Resources may be loaded asynchronously, unless they were already loaded by a `pc-view-preload` event.


### After Shown
<sup>See [[PCAfterShowEvent|PCAfterShowEvent]]</sup>

After the view is visible, a `pc-view-aftershow` event SHOULD be triggered on the view element. In this callback, the page should transition in from a 'blank' state.

### Before Hide
This is triggered when navigation away from this page is imminent. The event triggered contains two arrays: `args` that contains the arguments that the current view was shown with, and an optional `target` that contains the target view name at position `0`, and its arguments following that.

Calling `preventDefault()` on the passed event MAY prevent the page transition, but in some cases, it may be denied (such as for navigations instigated by the navbar.

This callback should transition out any elements (e.g., sinking any containers), to go to a 'blank' state so the next element can transition in, hopefully with as few jarring flashes as possible.

The event object passed to this method exposes the `waitUntil(Promise)` method, where the navigation event will not continue until the promise returns. This method MAY have a timeout: if the timeout occurs before the promise resolves, the navigation will continue.

### After Hidden
This is a general 'teardown' event. Extra DOM MAY be removed, an 

### Destroy
Before a view is removed from the page, a `pc-view-destroy` event is triggered on the view. In the handler for this event, all caches should be emptied, external event listeners cancelled, pending requests aborted, so on and so forth. This event is not cancellable (**TODO** check if this should be cancellable), and the view element will be removed from the DOM either after the handler returns or after a fixed interval (e.g., 100ms).

## Order of events

On page navigation:
 - `pc-view-preload` event is triggered on the view to show
 - `pc-view-beforehide` event is triggered on the current view
 - `pc-view-afterhide` event is triggered on the current view
 - `pc-view-beforeshow` is triggered on the next view
 - `pc-view-aftershow` is triggered on the **new** current view