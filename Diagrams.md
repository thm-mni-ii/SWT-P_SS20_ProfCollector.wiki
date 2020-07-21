### Class diagram
![Profcollector_class_diagram](images/Class_diagram.jpeg)

Since our project is a mix of devoloping a completely new game as well as expanding and fixing the given framework,
we decided to give you an overview of what we want to do. On the left side you can see what kind of classes we need for the **_Profcollector_** itself. On the right what we need to add to the framework so that the user have the possibility of playing our game and collect cards.
The intersection between both are the **Card class** because they are needed in both, the profcollecor as well as in the framework.


### State diagram

![Profcollector_state_diagram](images/State_diagram.jpg)

The picture above represents how the game cycle of the profcolletor works. Fist of all their is the problem that a user could lose connection asynchronously and because of that the game can end in each state. But the main flow looks like this. At the beginn one player starts and chooses an attribute. If the player wins he's the one choosing the attribute in the next round. Else the opponent chooses next. If one of them has no cards left the game ends.
