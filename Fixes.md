The below page will list out and describe fixes for things that you may experience.  

<details open>
<summary><h1>Common</h1></summary>

### "Resource Reload Failed" error
1. Unzip the pack
2. Navigate to `assets/minecraft/shaders`
3. Rename the `shaders` folder to anything else (such as `shaders_old`)
4. Re-zip the pack (optional)
5. Reload resource packs with `F3 + T` or select the unzipped version you created

### Requested Atlas Size exceeded
This can occur on certain GPUs, and may also just appear as the above error (please check your logs).  
There's no "fix" for it, since it's a hardware limitation, however you can work around it by reducing the size of the textures in the pack.  
Attached below is a script to automate the process. It requires [Powershell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5) (you likely already have it) and [ImageMagick](https://imagemagick.org/script/download.php) to be installed.

1. [Download the script](https://github.com/brickcraft-mc/brickcraft/blob/files/scripts/RESIZE_ZIP.bat) and put it somewhere
2. Drag Brickcraft's .zip file onto the script
3. Wait until the script is done
4. Move the `[RESIZED]` variant of the resource pack into your resource packs folder (if it's not already there)
5. Select the `[RESIZED]` variant of the resource pack in-game
</details>

-----

<details open>
<summary><h1>Version-Specific Issues</h1></summary>

<details>
<summary><h2>Version 2.6</h2></summary>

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