``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np

from TUGameEngine import TUGame

nParticle = 150
BigSphereLoc = np.array([0.0, 0.0, 0.0])
BigSphereR = 6.0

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

        for i in range(0, nParticle) :
            self.loc.append(np.array([0.,0.,0.]))
            self.vel.append(np.array([0., 0., 0.]))
            self.force.append(np.array([0., 0., 0.]))
            self.mass.append(1.0)

        self.initObjects()

        obj = self.addObject("Sphere", 0)
        obj.translate(BigSphereLoc[0],BigSphereLoc[1],BigSphereLoc[2])
        obj.scale(BigSphereR, BigSphereR, BigSphereR)
        obj.color(1, 1, 0, 1.0)
        obj = self.addObject("floor", 1)
        obj.translate(0, -0.5, 0)
        obj.scale(20, 1, 20)
        obj.color(1, 1, 1, 1.0)

        self.initObjects()

    def initObjects(self):
        for i in range(0, nParticle):
            self.loc[i] = np.array([
                myRand(-5., 5.0), 10.0, myRand(-5., 5)])
            self.vel[i] = np.array([0., 0., 0.])


    def frame(self):
        dt = self.getDt()

        super().frame()

        # simulate nParticle particles
        radius = 0.2
        gravity = np.array([0., -9.8, 0.0])

        # 시뮬레이션 : 속도, 위치 갱신
        for i in range(0, nParticle) :
            self.vel[i] += gravity * dt;
            self.loc[i] += self.vel[i] * dt;

        # 충돌했는가? 그러면 튕겨라.
        e = 0.5
        O = BigSphereLoc
        R = BigSphereR;
        penetration = 0.0

        for i in range(0, nParticle) :
            # 충돌인가?
            d = self.loc[i] - O
            dist = np.linalg.norm(d)
            if dist < radius+R :
                penetration = radius+R - dist
                N = d / dist
                self.loc[i] += (1.+e)*penetration*N
                v = self.vel[i]
                Nv = np.dot(N,v)
                if Nv < 0 : # 뚫고 들어가려는 속도를 가짐
                    # 뚤고 들어 가려는 속도의 크기: Nv*N
                    self.vel[i] -= (1.+e)*Nv*N






        glColor3f(1, 1, 0)
        for i in range(0, nParticle):
            self.drawBall(self.loc[i], radius)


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