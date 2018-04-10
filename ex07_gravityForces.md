``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np

from TUGameEngine import TUGame

NPART = 2

class myGame(TUGame.Game) :
    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.initObjects()

        self.cameraAt([0,150,0], [1,0,0])
        self.cam.setLens(60, 1, 0.1, 2000.)


        self.setBackground("bg_cosmos.jpg")


    def initObjects(self):
        global NPART
        self.loc = []
        self.vel = []
        self.mass = []
        self.force = []

        self.loc.append(np.array([0.,0.,0.]))
        self.vel.append(np.array([0., 0., 0.]))
        self.mass.append(500.0)
        self.force.append(np.array([0.,0.,0.]))

        for i in range(1, NPART):
            self.loc.append(np.array([
                60.0 * (random.random() - 0.5),
                0.0 * (random.random() - 0.5),
                60.0 * (random.random() - 0.5)]))

            self.vel.append(np.array([
                30.0 * (random.random() - 0.5),
                0.0 * (random.random() - 0.5),
                30.0 * (random.random() - 0.5)]))
            self.mass.append(random.random()+1.0)
            self.force.append(np.array([0.,0.,0.]))

    def frame(self):
        global NPART
        dt = self.getDt()

        super().frame()
        # your code here

        # compute force
        G = 10.0
        dt = 0.01
        glColor3f(1.,0.,0.)

        for i in range(0,NPART) :
            self.force[i] = np.array([0.,0.,0.])

        for i in range(0,NPART) :
            for j in range(i+1,NPART) :
                r = self.loc[j] - self.loc[i]
                d = np.linalg.norm(r)
                if d > 0.5 :
                    force = G*self.mass[i]*self.mass[j]*r/(d**3)
                    self.force[i] += force;
                    self.force[j] -= force;



        # numerical integration : simulation
        for i in range(0,NPART) :
            self.vel[i] = self.vel[i] + self.force[i]*(dt/self.mass[i])
            self.loc[i] = self.loc[i] + self.vel[i]*dt
            self.drawBall(self.loc[i], self.mass[i]**(1/3))





        super().afterFrame()


game = myGame(500,500, b"Hello My World")
game.grid(False)

def key(k, x,y) :

    if k is b' ' :
        if game.timer.timerRunning :
            game.timerStop()
        else :
            game.timerStart()
    elif k is b'r':
        game.timerReset()
        game.initObjects()

def draw() :
    game.frame()

game.start(draw, key)

```