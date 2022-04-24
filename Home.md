![mabanner](https://github.com/ilmheg/MultiAssist/blob/main/gh/banner.png?raw=true)

# What is MultiAssist?
MultiAssist is a fork of [AnimAssist](https://github.com/lmcintyre/AnimAssist) and [FBX2Havok](https://github.com/lmcintyre/fbx2havok/tree/master/Core) that aims to assist with animation modding within FFXIV. It contains a GUI and some improvements.

# What does MultiAssist enable me to do?
MultiAssist provides you with a skeleton with a baked animation. You can edit this output to your liking, including porting animations from other skeletons, making edits to the original animation, or even creating a completely new animation.

Whatever you do, these animations can then be repacked into a .pap file and imported into FFXIV.

<p align="center">
    <img width=400 src="https://user-images.githubusercontent.com/103583531/164982393-3df386b5-51af-4fc6-adff-85f47e7728c2.gif" width="600" />
    <p align="center"> 
        Au Ra with Crash Bandicoot's run, made with .fbx exports. 
    </p>
</p>

# What 3D editors can I use with MultiAssist?
Any 3D editor that supports .FBX import/export is compatible with the FBX files you will end up with. (**Note:** As of v0.2.0 you should import/export your FBX from blender before using it in other editors. I am currently investigating this issue.)

If you opt to use .hkx exports instead, you must be using 3Ds Max 2010 - 2022 with the [HavokMax plugin](https://github.com/PredatorCZ/HavokMax).

# Alternatives to MultiAssist
* [BlenderAssist](https://github.com/0ceal0t/BlenderAssist) by [0ceal0t](https://github.com/0ceal0t/)
    * Similar project to MultiAssist. The entire workflow is confined to blender minus file extraction/re-importing. 
* [VFXEditor](https://github.com/0ceal0t/Dalamud-VFXEditor) by [0ceal0t](https://github.com/0ceal0t/)
    * Easy and in-game way to swap animations, edit .pap timeline data, and much more.
* [AnimAssist](https://github.com/lmcintyre/AnimAssist) by [Perchbird](https://github.com/lmcintyre/AnimAssist)
    * All AnimAssist features are maintained in MultiAssist, but hey, doesn't mean it doesn't work.
