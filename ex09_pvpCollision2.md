``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np

from TUGameEngine import TUGame


def myRand(start, end) :
    interval = end - start
    return start + interval * random.random()

class myGame(TUGame.Game) :

    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.loc = []
        self.vel = []
        self.mass = []
        self.force = []

        self.cameraAt([0,30,10], [0,0,0], [0,1,0])
        for i in range(0,2) :
            self.loc.append(np.array([0.,0.,0.]))
            self.vel.append(np.array([0., 0., 0.]))
            self.force.append(np.array([0., 0., 0.]))
            self.mass.append(1.0)


        self.initObjects()


    def initObjects(self):
        self.loc[0] = np.array([-5., 0., 0.5])
        self.loc[1] = np.array([ 5., 0., 0.])
        self.vel[0] = np.array([ 5., 0., 0.])
        self.vel[1] = np.array([-5., 0., -0.5])
        self.mass[0] = 2.0
        self.mass[1] = 2.0



    def frame(self):
        dt = self.getDt()


        super().frame()

        for i in range(0, 2) :
            self.loc[i] += self.vel[i] * dt


        # 충돌인가?
        # 위치 중첩
        VecFrom0to1 = self.loc[1] - self.loc[0]
        dist = np.linalg.norm(VecFrom0to1)
        r = [self.mass[0]**(1./3.), self.mass[1]**(1./3.)]
        R = r[0] + r[1]
        if dist < R : ## 위치상 충돌
            penetration = R - dist
            N = np.array([-1.,0,0])
            self.loc[0] = self.loc[0] + penetration*N
            self.loc[1] = self.loc[1] - penetration*N
            # 속도가 서로 파고 드는가?
            Vrel = self.vel[0] - self.vel[1]
            if np.dot(Vrel,VecFrom0to1) > 0 :
                # 충돌 처리 (속도 갱신)
                m0 = self.mass[0]
                m1 = self.mass[1]
                M  = m0 + m1
                v0 = ((m0 - m1)*self.vel[0] + 2.0*m1*self.vel[1] )/ M
                v1 = ((m1 - m0)*self.vel[1] + 2.0*m0*self.vel[0]) / M
                self.vel[0] = v0
                self.vel[1] = v1





        for i in range(0, 2):
            self.drawBall(self.loc[i], r[i])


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