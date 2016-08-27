General structure of the engine:
![Class Retations](http://i.imgur.com/7D9WJAi.png)

Notes:
* Contexts are used to expose only a part of their parent's interface. They contain no logic, just data and setters.
* Window Render uses Window only to **get** and render the actual content.
* Window & Window Render are pure virtual classes, and their implementations are to be supplied by the _user_.