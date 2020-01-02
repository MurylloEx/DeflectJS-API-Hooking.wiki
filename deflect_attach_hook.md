Declaration:
```javascript
/**Attach all hooks to their target functions.
 * 
 * @param {Array} queueHook The array containing the hooks.
 */
function deflect_attach_hook(queueHook){...}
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
```

Return type:
```javascript
const DEFLECT_STATE_HOOKED          = 0x02;
const DEFLECT_STATE_FAILED          = 0x04;
```