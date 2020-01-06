Declaration:
```javascript
/**Create a hook structure to be queued and after attached.
 * 
 * @param {function} targFunc Target function to be hooked.
 * @param {function} newFunc New function that will replace the target function.
 * @param {number} hookType The hook type (DEFLECT_NATIVE_PRE_OPERATION_HOOK, DEFLECT_NATIVE_OVERWRITTEN_HOOK or DEFLECT_NATIVE_POST_OPERATION_HOOK).
 * @param {*} parent The parent object of target function (default: window).
 */
function deflect_create_native_hook(targFunc, newFunc, hookType, parent){...}
```

Usage:
```javascript
var hookStruct; //Struct that contains our hook data.
var hookQueue = []; //Queue where our hook will be added.

//Function that will replace the current window.alert
function hookedAlert(text){
    deflect_unpatch_original(hookStruct); //Unpatch the original function.
    let result = window.alert("Hooked: " + text);
    deflect_patch_original(hookStruct); //Patch again the original function.
    return result;
}

//Creating the stub that will intercept calls for window.alert
hookStruct = deflect_create_native_hook(window.alert, hookedAlert, DEFLECT_NATIVE_OVERWRITTEN_HOOK, window);

//Adding the hooks in the queue to be attached.
if (deflect_enqueue_hook(hookStruct, hookQueue) != DEFLECT_STATE_ENQUEUED){
    alert('Error!');
}

//Attaching all hooks in queue.
if (deflect_attach_hook(hookQueue) != DEFLECT_STATE_HOOKED){
    alert('Error!');
}
```

Hook types:
```javascript
const DEFLECT_NATIVE_PRE_OPERATION_HOOK     = 0x08;
const DEFLECT_NATIVE_OVERWRITTEN_HOOK       = 0x10;
const DEFLECT_NATIVE_POST_OPERATION_HOOK    = 0x20;
```

Return type:
```javascript
/** Struct/javascript object containing data of hook. */
{
    OriginalFunction: ...,
    OriginalFunctionName: ...,
    NewFunction: ...,
    Parent: ...,
    HookType: ...,
    HookState: ..., /** DEFLECT_STATE_WAITING */
    HookStub: ...,
    PatchAddr: ...,
    Guid: ...
}
```