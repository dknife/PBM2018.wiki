#### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np
import math

from TUGameEngine import TUGame


def myRand(start, end) :
    interval = end - start
    return start + interval * random.random()

class myGame(TUGame.Game) :

    def __init__(self, w, h, title):
        super().__init__(w,h,title)


        self.initObjects()


    def initObjects(self):
        return



    def frame(self):
        dt = self.getDt()


        super().frame()

        

        super().afterFrame();

game = myGame(500,500, b"Collision")
game.grid(True)


def key(k, x,y) :
    if k is b' ':
        if game.timer.timerRunning:
            game.timerStop()
        else:
            game.timerStart()
    if k is b'r':
        game.initObjects()


def draw():
    game.frame()

game.start(draw, key)
```

#### Particle.py
```
```