## How to setup Valheim server
### Requirements

1. If these files are to be generated from seed for a specific world then they need to be generated in the game. There should be a .DB and .FWL file.
   1. The world files should be located in the hidden .config directory -- `..../.config/unity3d/IronGate/Valheim/worlds_local`
   1. Make sure to update the `WORLD_NAME` environment variable to match the file names that were imported if hosting a generated custom world from seed. 
1. Add all necessary player ids to the `adminlist.txt` file. (no restart is required for these changes to take effect). 
1. Open up `UDP` ports `2456-2458` to allow external access. 