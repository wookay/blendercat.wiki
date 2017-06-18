```julia
set(bpy.context.object.location, (2,3,4))  # bpy.context.object.location = (2,3,4)
set(bpy.context.object.location.x, +, 2)   # bpy.context.object.location.x += 2

bpy.context.object.location
bpy.context.object.location.x
```