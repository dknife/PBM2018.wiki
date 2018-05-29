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
        root2 = math.sqrt(2.0)
        for i in range(10) :
            self.particle[i].set(np.array([myRand(-3,3),5.0,myRand(-3,3)]))
            self.particle[i].setRadius(0.2)
            self.particle[i].setGravity(np.array([0., -9.8, 0.]))
            self.particle[i].setColPlane(np.array([1.0/root2, 1.0/root2, 0.]), 0)

        return



    def frame(self):
        dt = self.getDt()


        super().frame()

        for p in self.particle :
            p.simulate(dt)
            p.colHandle()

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
        self.colPlane = np.array([0., 1., 0., 0.])

        return

    def draw(self):
        glPushMatrix()
        glTranslatef(self.loc[0], self.loc[1], self.loc[2])
        glutSolidSphere(self.radius, 20, 20)
        glPopMatrix()

    def set(self, loc, vel=np.array([0., 0., 0.])):
        self.loc = loc
        self.vel = vel

    def setColPlane(self, N, d):
        self.colPlane[0] = N[0]
        self.colPlane[1] = N[1]
        self.colPlane[2] = N[2]
        self.colPlane[3] = d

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

    def colHandle(self):
        N = np.array([self.colPlane[0], self.colPlane[1], self.colPlane[2]])
        d = self.colPlane[3]
        p0 = d*N

        u = self.loc - p0

        penetration = -np.dot(u,N)
        e = 1.0

        if penetration > 0 : # 중심이 평면을 뚫고 들어갔다.
            self.loc += (1+e)*penetration*N
            penVel = -np.dot(self.vel, N)
            if penVel > 0 :
                self.vel = self.vel + (1.+e)*penVel*N

```