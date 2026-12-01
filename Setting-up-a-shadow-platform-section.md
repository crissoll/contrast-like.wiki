# Setup
1. First here is the basic room geometry:<br>
<img width="600" alt="Bare Scene" src="https://github.com/user-attachments/assets/1f6cc309-59a9-4ab7-a658-188a237a5d52" />
<br>
Figure 1: Basic Setup<br>
each node also need to have a "MeshInstance3D" children to make it render properly. you can drag into the scene the file "scenes\game_objects\cube_obstacle.tscn", then make it local using the context menu, and then edit its children.
<br>
<img width="356" alt="image" src="https://github.com/user-attachments/assets/3e420d4d-19c9-48c5-a03c-528825ec61f4" />
<br>
Figure 2: collisions for the wall. the 4th layer, called "wall-shadow-receiver", make it interact with the light and with the player
<br>
2. Also, there should be a "World Environment" Node to make light work properly. the simplest configuration is this:<br>
<img width="442" height="467" alt="image" src="https://github.com/user-attachments/assets/080219ad-b4ba-4a37-81d2-949ec4bee951" />
<br>
Figure 3: World Environment <br>
<br>
3. Then i'll add the player, that is found at \scenes\player\player.tscn
<br>
4. Now we can add a light, by inserting a "SpotLight3D" node (the only one supported for now ... #15)
5. After this, add a "CollidableLight" node, and set its parameters. Light should the previously created light, while Level Container must be a Node3D that contains all the nodes you want to cast shadows; you can set it as the root. Shadow Container can be any Node3D; all generated collisions will be put inside.
6. you can put as many obstacles as you want, for example using the previous "cube_obstacle"
7. now your scene should be something like this <br>
<img width="1470" height="661" alt="image" src="https://github.com/user-attachments/assets/91b018d7-49b5-41df-b98f-9e65859fb031" />
<br>
8. if you run it, it should work properly:
<img width="1125" height="647" alt="image" src="https://github.com/user-attachments/assets/b4296233-9c16-43a8-aa45-b255165d95a9" />
<img width="1122" height="641" alt="image" src="https://github.com/user-attachments/assets/820ab1c0-ce26-4cd4-b4ce-aa048808071c" />
