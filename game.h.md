This page is relevant for anyone interested in porting the game.

# Functionality:
game.h is responsible for initialization of the bare essentials required by the game by invoking some PLATFORM_* functions. Then it initializes the scene_manager to begin the main menu scene. It will first call the main menu's scene initializer callback, then its loop callback, and then its cleanup callback.

See scene_manager.h for more information regarding how scenes work.

After initializing the current scene, game.h will give control of the game loop to whatever scene is currently active (p_scene_manager->p_active_scene). If the scene exits out of it's game loop callback then game.h will call that scene's cleanup callback. If p_active_scene is null (0) following the previous scene's exit, the game will close. Otherwise it will call the initialize callback of the current p_active_scene, and enter that scene's loop callback.