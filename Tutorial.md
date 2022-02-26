
### 1. Import .psk
You don't need to set up import options.<br>
Just click the import button and select a psk file.<br>
![import_psk](https://user-images.githubusercontent.com/69258547/155827059-cf1c501e-60e4-44ae-af25-6c3ae6b401dc.png)<br>
\* Prease note that this step will change the unit scale to 0.01.

### 2. Import .gltf (Optional)
.psk has shading problems due to broken normals.<br>
So if you want perfect normals, you need to use gltf together.<br>

Import .gltf with [the gltf plugin](https://github.com/KhronosGroup/glTF-Blender-IO).<br>
![import_gltf](https://user-images.githubusercontent.com/69258547/155827311-54ebd065-8099-4757-b130-aea24e95dfab.png)


### 3. Combine psk skeleton and gltf mesh (Optional)
If you imported gltf, you need to combine psk's armature and gltf's mesh.<br>
Select psk's armature and gltf's armature.<br>
Then, open the `PSK/PSA` panel and click `Combine psk and gltf`.<br>
![select_armature](https://user-images.githubusercontent.com/69258547/155827439-53e6d79d-4160-4fa4-a4a3-aa504ef639ed.png)
![combine](https://user-images.githubusercontent.com/69258547/155827521-1df95def-c3bc-462b-b4c9-199c2476efc6.jpg)

### 4. Edit mesh
Edit mesh whatever you want.

### 5. Save .blend
Save the scene as .blend before exporting.

### 6. Select an armature
Select the armature you want to export.<br>
![select_armature2](https://user-images.githubusercontent.com/69258547/155827686-d63f3aca-ab3d-40ea-8866-09aa30f74e93.png)
### 7. Export as fbx
Open the `PSK/PSA` panel and click `Export as fbx`.<br>
You don't need to set up export options.<br>
![export](https://user-images.githubusercontent.com/69258547/155827682-21e88b0e-d676-4e49-80f3-91ed214d5ffd.jpg)

### 8. Done!
The fbx file will be generated in the same directory as `.blend` file


