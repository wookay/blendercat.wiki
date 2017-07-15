* bpy.so
   ```
   lib/darwin-9.x.universal$ ln -s /usr/local/Cellar/python3/3.6.1/Frameworks/Python.framework/Versions/3.6 python
   build_darwin$ cmake ../blender -DWITH_PYTHON_MODULE=ON -DWITH_PYTHON_INSTALL=OFF

   build_darwin$ cmake ../blender-2.78c  -DWITH_PYTHON_MODULE=ON -DWITH_PYTHON_INSTALL=OFF -DWITH_CODEC_QUICKTIME=OFF -DWITH_IMAGE_OPENEXR=OFF -DWITH_OPENIMAGEIO=OFF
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