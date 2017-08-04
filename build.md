* bpy.so
   ```
   lib/darwin-9.x.universal$ ln -s /usr/local/Cellar/python3/3.6.1/Frameworks/Python.framework/Versions/3.6 python

   build_darwin$ cmake ../blender-2.78c  -DWITH_PYTHON_MODULE=ON -DWITH_PYTHON_INSTALL=OFF -DWITH_CODEC_QUICKTIME=OFF
   ```

* pyjulia
  - https://github.com/JuliaPy/pyjulia
```python
>>> import julia
>>> jl = julia.Julia(jl_runtime_path="/Applications/Julia-0.5.2.app/Contents/Resources/julia/bin/julia")
>>> jl.eval('1+2')
3

>>> bpy.context.object.location.x += 10
>>> jl.eval('using PyCall')
>>> jl.eval('@pyimport bpy')
>>> jl.eval('py"bpy.context.object.location.x"')
10.0

>>> 
```

https://gist.github.com/xunkai55/6331fdd3446257cf5b4a98f202727245
```

cd $THE_FOLDER_YOU_BUILD/bin
cd ..

ln -s bin/blender.app/Contents/Resources

python3 -c "import bpy ; bpy.ops.render.render(write_still=True)"
 
```