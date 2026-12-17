# mona-font-minecraft
This is an **unofficial** implementation of the <a href="https://github.com/MonadABXY/mona-font">Mona font color emojis</a> into Minecraft:<br>
<img width="432" height="135" alt="MonaEmojiExample" src="https://github.com/user-attachments/assets/db2c780c-2b39-4ceb-97e1-7b8848c275bc" /><br>
=\> [Mona font repo](https://github.com/MonadABXY/mona-font) <br><br>
**Download Resource Packs from releases:** https://github.com/rainy-bear/mona-font-minecraft/releases <br>
<hr>
Try the command in <a href="https://github.com/rainy-bear/mona-font-minecraft/blob/main/example.txt">example.txt</a> to see if it renders.<br><br>

Mona color emojis are the wrong size (12×12 px) to look good with default Minecraft rendering (8×8px, rescaled up by GUI scale or rendered at the increased resolution if using a .ttf provider).<br>
The solution for this is to use the following idea:<br>
* GUI 1 is 8px, so it cannot display a 12px file without downsizing it :(
* GUI 2 is 16px, so use 75% size resulting in 12px which is 1:1
* GUI 3 is 24px, so use 100% size resulting in 24px which is 2:1
* GUI 4 is 32px so use 75% size resulting in 24px which is 2:1<br><br>
=>GUI 3 should use pack "2n+1"   <img width="48" height="48" alt="pack" src="https://github.com/user-attachments/assets/0f838305-8fad-457c-9acf-83575656bf1b" />.<br>
=>GUI 2 and 4 should use pack "2n" <img width="48" height="48" alt="pack" src="https://github.com/user-attachments/assets/97eafc0d-3feb-4361-ab15-a806b101f940" />.<br>
<br>

Sadly, I am not aware of any way to automatically do this GUI-scale based resizing with resource packs.<br>
For some reason, setting the mona font color emoji ttf as a provider does not result in Minecraft recognizing them and rendering them. If this is fixable, it might be a better implementation. <br>
Due to the GUI scale compatibility issues, the pack uses private-use areas of unicode so it doesn't potentially degrade the aesthetics of the regular unicode.<br>
The unicode re-mapping is documented in  <a href="https://github.com/rainy-bear/mona-font-minecraft/blob/main/mapping.txt">mapping.txt</a><br>
<hr>
Using the command in <a href="https://github.com/rainy-bear/mona-font-minecraft/blob/main/Command_Block.txt">Command_Block.txt</a> at GUI scale 4:

https://github.com/user-attachments/assets/7a04eb57-13c9-4580-a6c3-caf7591c81f3

# Oi you got a loicense for that mate?<br>
This implementation of the Mona font uses SIL OFL v1.1, resulting from it being a mapped glyph extraction/render of the Mona font: https://github.com/MonadABXY/mona-font and following Condition 5. of SIL OFL 1.1:<br>
> The Font Software, modified or unmodified, in part or in whole,
    must be distributed entirely under this license, and must not be
    distributed under any other license. The requirement for fonts to
    remain under this license does not apply to any document created
    using the Font Software.
<br>
Refer to Mona license(s) under <a href="https://github.com/rainy-bear/mona-font-minecraft/tree/main/LICENSE_mona_font">LICENSE_mona_font</a> for more detail on the "mona.txt" license file and other licenses included in the <a href="https://github.com/MonadABXY/mona-font/releases/tag/2026.10.09">Mona Font github release</a> which may or may not apply to these resource packs too.<br>
