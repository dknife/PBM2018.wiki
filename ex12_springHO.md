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

def drawSpring(l0, l1) :
    glDisable(GL_LIGHTING)
    glColor3f(0,0,0)
    glBegin(GL_LINES)
    glVertex3f(l0[0], l0[1], l0[2])
    glVertex3f(l1[0], l1[1], l1[2])
    glEnd()
    glEnable(GL_LIGHTING)




class myGame(TUGame.Game) :



    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        obj = self.addObject("StaticCube", 1)
        obj.scale(0.1, 1.0, 0.2)
        obj.translate(-0.0, 1.0, 0)

        obj.color(1, 1, 0, 1.0)

        obj = self.addObject("mass", 1)

        self.fixedPoint = np.array([0.0, 0.5, 0.0])
        self.loc = np.array([1.0, 0.5, 0.0])
        self.mass = 1.0
        self.vel = np.array([2.0, 0.0, 0.0])
        self.force = np.array([0.0, 0.0, 0.0])
        self.k = 10.0
        self.l0 = 1.0


        obj.translate(self.loc[0], self.loc[1], self.loc[2]);
        obj.scale(0.1, 0.1, 0.1)
        obj.color(1,0,0,1.0)



        self.cameraAt(np.array([2,2,2]), np.array([0,0,0]))

        self.initObjects()


    def initObjects(self):


        return



    def frame(self):
        dt = self.getDt()


        super().frame()

        # 현재 스프링 길이 l
        l = self.fixedPoint - self.loc
        d = np.linalg.norm(l)
        Fdir = l/d

        self.force = self.k * (d-self.l0) * Fdir

        ## simulation
        a = self.force / self.mass# + np.array([0,-9.8, 0.0])
        self.vel = self.vel + a * dt
        self.loc = self.loc + self.vel * dt


        drawSpring(self.fixedPoint, self.loc)
        massObj = self.scene.find("mass")
        massObj.translate(self.loc[0], self.loc[1], self.loc[2])


        super().afterFrame()

game = myGame(500,500, b"Spring")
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