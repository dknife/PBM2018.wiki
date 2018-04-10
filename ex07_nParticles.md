``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np

from TUGameEngine import TUGame

nParticle = 50

def myRand(start, end) :
    interval = end - start
    return start + interval * random.random()

class myGame(TUGame.Game):

    def __init__(self, w, h, title):
        super().__init__(w, h, title)

        self.loc = []
        self.vel = []
        self.mass = []
        self.force = []

        for i in range(0, nParticle) :
            self.loc.append(np.array([0.,0.,0.]))
            self.vel.append(np.array([0., 0., 0.]))
            self.force.append(np.array([0., 0., 0.]))
            self.mass.append(1.0)

        self.initObjects()

        self.cameraAt([0,20,70], [0,0,0])


        self.setBackground(b"cosmos.jpg")

    def initObjects(self):

        for i in range(0, nParticle) :
            self.loc[i] = np.array([
                myRand(-40.0, 40.0), myRand(-10., 10.), myRand(-40.,40)])
            self.vel[i] = np.array([
                myRand(-40.0, 40.0), myRand(-10., 10.), myRand(-40.,40)])


    def frame(self):

        dt = self.getDt()

        super().frame()
        # your code here
        dt = 0.01
        # compute force

        # integration
        for i in range(0, nParticle) :
            self.loc[i] += self.vel[i]*dt

        glColor3f(1,1,0)
        for i in range(0,nParticle) :
            self.drawBall(self.loc[i], 0.5*self.mass[i]**(1./3.))

        super().afterFrame()


game = myGame(500, 500, b"gravity")
game.grid(True)


def key(k, x, y):
    if k is b' ':
        if game.timer.timerRunning:
            game.timerStop()
        else:
            game.timerStart()
    elif k is b'r':
        game.timerReset()
        game.initObjects()


def draw():
    game.frame()


game.start(draw, key)

```