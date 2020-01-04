## Welcome to the DeflectJS API Hooking wiki!

DeflectJS is an engine for global hooks in javascript that make easier create your own detour/hook in specific functions.

### deflect.js
```javascript
1. deflect_create_hook(targFunc, newFunc, hookType, parent)
2. deflect_create_native_hook(targFunc, newFunc, hookType, parent)
3. deflect_generate_guid()
4. deflect_enqueue_hook(hookStruct, queueHook)
5. deflect_dequeue_hook(hookGuid, queueHook)
6. deflect_attach_hook(queueHook)
7. deflect_detach_hook(queueHook)
8. deflect_patch_original(hookStruct)
9. deflect_unpatch_original(hookStruct)
```

Load our hook engine in head tag.
```html
<script type="text/javascript" src="deflector/deflector.js"></script>
```

**NOTE: DeflectJS works only in javascript, the TypeScript version will be available soon.**