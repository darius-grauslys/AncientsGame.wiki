All significant events that occur during gameplay which should be consistent between clients should be executed via Game Actions.

The Game struct contains a member m_game_action_handler which manages such game actions. The types of game actions are found within the enum Game_Action_Kind. For each such enum type, there is a helper function in game_actions.h prefixed with invoke_action__ and followed by the corresponding enum Game_Action_Kind. These function helpers should be used for the dispatching of every game action.

TLDR; If you write code that interacts with the game world, use functions defined in game_action.h to do this.