Strategy player is directly inherit from LyraCharacter.

## Strategy Core Player Component

Player is invincible so camera movement is handle by moving player. The logic is implemented in this component. It is just using standard Pawn add movement input to move the player pawn.

Handle binding input for player for strategy camera (?)

	- Camera Move ( WASD)

	- Camera Drag ( Middle Mouse)

	- Camera Edgescroll ( Mouse near screen edge )

	- Camera Rotate ( Q E )

	- Camera Zoom ( Mouse Wheel )
*All input can be map by player and can be map to gamepad.*

Camera Zoom movement is handled by blending between Lyra Camera Mode that designer can design by LyraCameraModeTriggerMapping DataAsset which pair a Camera Mode with a float value for priority

     Mouse Wheel Down < ---------- > Mouse Wheel Up

     Lower Value Camer Mode < --- > Default Camera Mode < --- > Higher Value Camera Mode