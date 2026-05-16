The below page will list out and describe fixes for things that you may experience.  

<details open>
<summary><h1>Common</h1></summary>

### "Resource Reload Failed" error
#### Requested Atlas Size exceeded
This can occur on certain GPUs, and may also just appear as the above error (_**please check your logs**_).  
There's no "fix" for it, since it's a hardware limitation, however you can work around it by reducing the size of the textures in the pack.  
1. Go to [this webpage](https://brickcraft-mc.github.io/tools/resize.html)
2. Drop your Brickcraft ZIP file onto the middle area
3. Toggle the switch on the Resize Textures section to enable it
3a. (Optional) Adjust the scale. 50% should cover most cases, but going lower may be necessary, at the expense of quality.
4. Click the Start Processing button below it.
5. Wait for it to process
6. Download the processed pack (will have `[RESIZED]` at the start of the name)
7. Put that pack in your Resource Packs folder and select it
</details>

-----

<details open>
<summary><h1>Brickcraft Version-Specific Issues</h1></summary>

<details>
<summary><h2>Version 2.6</h2></summary>

### "Resource Reload Failed" error
1. Unzip the pack
2. Navigate to `assets/minecraft/shaders`
3. Rename the `shaders` folder to anything else (such as `shaders_old`)
4. Re-zip the pack (optional)
5. Reload resource packs with `F3 + T` or select the unzipped version you created

### Black outlines on Stone on Extreme Edition 2.6:
1. Unzip the pack
2. Navigate to `assets/minecraft/models/block/.parents`
3. Replace brick_one_colored_flat_sides with the following file: [brick_one_colored_flat_sides.json](https://github.com/user-attachments/files/20584918/brick_one_colored_flat_sides.json)
4. Re-zip the pack (optional)
5. Reload resource packs with `F3 + T` or select the unzipped version you created

### Missing textures (black/pink) on Stone tools:
1. Unzip the pack
2. Navigate to `assets/minecraft/textures/brickcraft/material/plastics/shader_support`
3. Download the following texture files and add them to the folder
4. Re-zip the pack (optional)
5. Reload resource packs with `F3 + T` or select the unzipped version you created

| Base | Normal | Specular |
| ---- | ------ | -------- |
| `plastic05.png` | `plastic05_n.png` | `plastic05_s.png` |
| <a href="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05.png" target="_blank" rel="noopener noreferrer"><img width=256 src="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05.png"></a> | <a href="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05_n.png" target="_blank" rel="noopener noreferrer"><img width=256 src="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05_n.png"></a> | <a href="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05_s.png" target="_blank" rel="noopener noreferrer"><img width=256 src="https://raw.githubusercontent.com/brickcraft-mc/brickcraft/refs/heads/files/images/plastic05_s.png"></a> |
</details>

</details>

-----

<details open>
<summary><h1>Minecraft Version-Specific Issues</h1></summary>

<details>
<summary><h2>Version 26.1</h2></summary>

### Pack Not Appearing

There is a mismatch between the expected fields and the fields the resource pack provides.  
Follow the steps below to fix it.
1. Go to [this webpage](https://brickcraft-mc.github.io/tools/resize.html)
2. Drop your Brickcraft ZIP file onto the middle area
3. Toggle the switch on the Format section to enable it
4. Click the Start Processing button below it.
4. Wait for it to process
5. Download the processed pack (will have `[FIXED]` at the start of the name)
6. Put that pack in your Resource Packs folder and select it

</details>

</details>