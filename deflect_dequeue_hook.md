Declaration:
```Javascript
/**Remove the hook of queue.
 * 
 * @param {string} hookGuid The Global Unique Identifier (GUID) of hook in queue.
 * @param {Array} queueHook The array containing the hooks.
 */
function deflect_dequeue_hook(hookGuid, queueHook){...}
```

Usage:
```javascript
var hookStruct;
var hookQueue = [];

hookStruct = deflect_create_hook(...);

if (deflect_enqueue_hook(hookStruct, hookQueue) == DEFLECT_STATE_ENQUEUED){
    //Successful enqueued.
    if (deflect_dequeue_hook(hookStruct.Guid, hookQueue) == DEFLECT_STATE_DEQUEUED){
        //Successful dequeued.
        console.log(`Hook with Guid: ${hookStruct.Guid} dequeued!`);
    }
}
```

Return type:
```javascript
const DEFLECT_STATE_FAILED          = 0x04;
const DEFLECT_STATE_DEQUEUED        = 0x20;
```