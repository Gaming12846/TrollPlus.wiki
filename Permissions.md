This page details all the permissions for TrollPlus, including their descriptions and default levels.

## General Permissions

- **trollplus.***
   - **Default**: Operators
   - **Description**: Grants access to all commands within the TrollPlus plugin. Use this permission to provide full control over all TrollPlus functionalities.
- **trollplus.version**
   - **Default**: Default
   - **Description**: Allows the use of the /trollplus version command to display the current version of TrollPlus installed on your server.
- **trollplus.reload**
   - **Default**: Operators
   - **Description**: Grants access to the /trollplus reload command, which reloads the plugin’s configuration, language files, and blocklist.
- **trollplus.blocklist.***
   - **Default**: Operators
   - **Description**: Provides access to all blocklist-related subcommands. This is a wildcard permission that encompasses the add and remove commands.
- **trollplus.blocklist.add**
   - **Default**: Operators
   - **Description**: Allows the use of the /trollplus blocklist add [player] command to add a player to the blocklist.
- **trollplus.blocklist.remove**
   - **Default**: Operators
   - **Description**: Grants permission to use the /trollplus blocklist remove [player] command to remove a player from the blocklist.
- **trollplus.settings**
   - **Default**: Operators
   - **Description**: Provides access to the /trollplus settings command, which opens the settings GUI for in-game configuration.

## Feature Permissions

- **trollplus.troll**
   - **Default**: Operators
   - **Description**: Grants access to the /troll [player] command, which opens the troll GUI for trolling a specified player.
- **trollplus.bows**
   - **Default**: Operators
   - **Description**: Allows the use of the /trollbows command to access the troll bows GUI.

## Important Notes

- Ensure you assign these permissions based on the level of control you want to provide to users.
- Permissions with the Operators default are typically reserved for server operators or administrators.