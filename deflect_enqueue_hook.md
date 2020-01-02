Declaration:
```javascript
/**Add the hook in queue to be attached.
 * 
 * @param {*} hookStruct Hook structure returned in deflect_create_hook(...) function.
 * @param {Array} queueHook The array containing the hooks.
 */
function deflect_enqueue_hook(hookStruct, queueHook){...}
```

Usage:
```javascript
var hookStruct;
var hookQueue = [];

hookStruct = deflect_create_hook(...);

var result = deflect_enqueue_hook(hookStruct, hookQueue);
```

Return type:
```javascript
const DEFLECT_STATE_FAILED          = 0x04;
const DEFLECT_STATE_ENQUEUED        = 0x08;
```