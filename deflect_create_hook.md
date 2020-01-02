Declaration:
```javascript
/**Create a hook structure to be queued and after attached.
 * 
 * @param {function} targFunc Target function to be hooked.
 * @param {function} newFunc New function that will replace the target function.
 * @param {number} hookType The hook type (DEFLECT_PRE_OPERATION_HOOK, DEFLECT_OVERWRITTEN_HOOK or DEFLECT_POST_OPERATION_HOOK).
 * @param {*} parent The parent object of target function (default: window).
 */
function deflect_create_hook(targFunc, newFunc, hookType, parent){...}
```

Usage:
```javascript
var hookStruct;

function sum(a, b){
    return a + b;
}

function sumHooked(a, b){
    //Will be equals: sum(a+1, b+1) => 2 + sum(a, b).
    return hookStruct.OriginalFunction(a+1, b+1);
}

hookStruct = deflect_create_hook(sum, sumHooked, DEFLECT_OVERWRITTEN_HOOK);
```

Hook types:

```javascript
const DEFLECT_PRE_OPERATION_HOOK    = 0x01;
const DEFLECT_OVERWRITTEN_HOOK      = 0x02;
const DEFLECT_POST_OPERATION_HOOK   = 0x04;
```

Return type of **deflect_create_hook**:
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