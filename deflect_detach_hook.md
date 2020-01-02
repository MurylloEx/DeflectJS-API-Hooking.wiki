Declaration:
```javascript
/**Detach all hooks of their target functions.
 * 
 * @param {Array} queueHook The array containing the hooks.
 */
function deflect_detach_hook(queueHook){...}
```

Usage:
```javascript
var hookStruct;
var hookQueue = [];

hookStruct = deflect_create_hook(...);

if (deflect_enqueue_hook(hookStruct, hookQueue) == DEFLECT_STATE_ENQUEUED){
    //Successful enqueued.
}

if (deflect_attach_hook(hookQueue) == DEFLECT_STATE_HOOKED){
    //Successful hooked.
    alert('Hooked!');
}

if (deflect_detach_hook(hookQueue) == DEFLECT_STATE_UNHOOKED){
    //Successful unhooked.
    alert('Unhooked!');
}
```

Return type:
```javascript
const DEFLECT_STATE_FAILED          = 0x04;
const DEFLECT_STATE_UNHOOKED        = 0x10;
```