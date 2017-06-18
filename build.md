* bpy.so
   ```
   blender-build/build_darwin cmake ../blender -DWITH_PYTHON_MODULE=ON -DWITH_PYTHON_INSTALL=OFF
   ```

* pyjulia
  - https://github.com/JuliaPy/pyjulia
```python
>>> import julia
>>> jl = julia.Julia(jl_runtime_path="/Applications/Julia-0.5.2.app/Contents/Resources/julia/bin/julia")
>>> jl.eval('1+2')
3
```