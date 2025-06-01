This page documents errors I encountered when working with Mixin (and Mixin Extras)

# Error Cases

## InjectionError: Critical injection failure
```
Caused by: org.spongepowered.asm.mixin.injection.throwables.InjectionError: Critical injection failure: 
Callback method ... in mod_id.mixins.json:Mixin from mod ... failed injection check, (0/1) succeeded. 
Scanned 0 target(s). No refMap loaded.
```

### Possible Causes & Fixes
- **Check your mixin setup**, especially in multi-loader environments (Fabric, Neofiorge, Forge).  
Differences in loader-specific code can lead to your target not being found.

- **Inspect target class's bytecode** to ensure your mixin is pointing to the correct instruction.  
Subtle changes - like a `double`now being converted to a `float` after an update - can break your injection (Important with MixinExtras @Definition and @Expression).
In multi-loader projects, check the bytecode for each failing platform separately.

- **Dev vs. Production mismatch:**
Sometimes, a mixin works in your dev environment but fails in production.  
This can happen if the target method or class was changed or removed in a newer version.  
To investigate, run Minecraft with the JVM argument: `-Dmixin.dumpTargetOnFailure=true`.
If an injection fails, the corresponding target class will be dumped into the `.mixin.out` directory.  
You can then compare it to your mixin and adjust accordingly.