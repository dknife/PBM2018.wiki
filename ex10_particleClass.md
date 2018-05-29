#### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np
import math

import Particle

from TUGameEngine import TUGame


def myRand(start, end) :
    interval = end - start
    return start + interval * random.random()

class myGame(TUGame.Game) :

    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.particle = []
        for i in range(10) :
            self.particle.append(Particle.Particle())


        self.initObjects()


    def initObjects(self):
        for i in range(10) :
            self.particle[i].set(np.array([myRand(-10,10),5.0,myRand(-10,10)]))
            self.particle[i].setRadius(0.2)
            self.particle[i].setGravity(np.array([0., -9.8, 0.]))

        return



    def frame(self):
        dt = self.getDt()


        super().frame()

        for p in self.particle :
            p.simulate(dt)

        for p in self.particle :
            p.draw()


        super().afterFrame()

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
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import math
import numpy as np

class Particle :

    def __init__(self):
        self.loc = np.array([0.,0.,0.])
        self.vel = np.array([0.,0.,0.])
        self.radius = 1.0
        self.mass = 1.0
        self.force = np.array([0., 0., 0.])
        self.gravity = np.array([0., 0., 0.])

        return

    def draw(self):
        glPushMatrix()
        glTranslatef(self.loc[0], self.loc[1], self.loc[2])
        glutSolidSphere(self.radius, 20, 20)
        glPopMatrix()

    def set(self, loc, vel=np.array([0., 0., 0.])):
        self.loc = loc
        self.vel = vel

    def setRadius(self, r):
        self.radius = r

    def setMass(self, m):
        self.mass = m
        self.radius = m**(1.0/3.0)

    def setGravity(self, g):
        self.gravity = g

    def addForce(self, f):
        self.force += f

    def resetForce(self):
        self.force = np.array([0., 0., 0.])

    def simulate(self, dt):
        acc = self.gravity + self.force / self.mass
        self.vel = self.vel + acc*dt
        self.loc = self.loc + self.vel*dt

```