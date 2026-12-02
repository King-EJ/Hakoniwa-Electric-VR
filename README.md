HAKONIWA ELECTRIC VR  (BepInEx 6 IL2CPP mod, OpenXR)
====================================================

<img width="1658" height="949" alt="Hakoniwa Electric_ VR Workshop" src="https://github.com/user-attachments/assets/5db9456b-6950-4195-bc8a-2375b41fb409" />



INSTALL
-
unzip to game folder, only tested with virtual desktop XR
  If the headset stays black: add -force-d3d11 to the game's launch options.

HOW IT LOOKS
-
  Diorama view (default): the stage stands on a "table" in front of you as a miniature. Lean in, look around and
  under things with your head. The middle of the table is where the game camera looks:
    - right stick left / right  = turn the stage (the game camera turns, the miniature turns with it)
    - right stick up / down     = zoom (the miniature gets bigger / smaller)
    - left stick                = pan the camera over the stage
    - when the game zooms in on a puzzle / object, the table moves to it and zooms in too
  **Camera view (right stick click): your eyes are where the game camera is.**
  Menus / title / popups: the game's picture on a floating screen. On a stage the HUD floats in front of you
  (see-through).

CONTROLS
-
  * Right hand = the mouse: a laser comes out of the right controller, the RIGHT TRIGGER clicks.
    pointing at the stage: hovers / clicks exactly what you point at (circuit pieces, objects)
    pointing at the floating screen: the mouse is there (menus, HUD buttons)
    hold Y (0.6 s): laser on / off
  * X+Y = Start (the game's gamepad controls)
  * Both stick clicks = re-centre (stand / sit where you like, then press)
  * hold both = VR settings menu

SETTINGS  
(BepInEx/config/hakoniwaelectric.vr.cfg - changes apply live; or the VR settings menu)

  [Diorama] 
  - TableSize      0.9   how big the miniature is (metres for the part the game camera shows)
            TablePlace     0,0.55,0.75  middle of the table from your eyes (right, down, forward)
            TurnsWithGameCamera, RightStickZooms, ZoomSpeed, HandPointer
            
  [View]
 -  StartInCameraView, RightStickClickSwitchesView, Shadows, PostProcessing, ...
  
  [UI]
  - ![Uploading Hakoniwa Electric_ VR Workshop.png…]()
HudDistance / HudWidth (stage HUD), MenuScreenDistance / MenuScreenWidth (menus)

Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.



