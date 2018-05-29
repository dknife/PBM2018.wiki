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
        self.loc[0] = np.array([-5., 0., 1.0])
        self.loc[1] = np.array([ 5., 0., -1.0])
        self.vel[0] = np.array([ 15., 0., 0.])
        self.vel[1] = np.array([-15., 0., 0.])
        self.mass[0] = 9.0
        self.mass[1] = 2.0



    def frame(self):
        dt = self.getDt()


        super().frame()

        for i in range(0, 2) :
            self.loc[i] += self.vel[i] * dt


        # 충돌인가?
        # 위치 중첩
        N = self.loc[0] - self.loc[1]
        dist = np.linalg.norm(N)
        N = N / dist;

        r = [self.mass[0]**(1./3.), self.mass[1]**(1./3.)]
        R = r[0] + r[1]
        if dist < R : ## 위치상 충돌
            penetration = R - dist
            self.loc[0] = self.loc[0] + penetration*N
            self.loc[1] = self.loc[1] - penetration*N
            # 속도가 서로 파고 드는가?
            Vrel = self.vel[0] - self.vel[1]
            if np.dot(Vrel,N) < 0 :
                # 충돌 처리 (속도 갱신)
                m0 = self.mass[0]
                m1 = self.mass[1]
                M  = m0 + m1
                v0 = np.dot(N, self.vel[0])
                v1 = np.dot(N, self.vel[1])

                e = 0.5;
                J = (1+e)*(v1-v0)*m0*m1/(m0+m1)

                v0new =  J/m0 + v0;
                v1new = -J/m1 + v1;

                self.vel[0] = self.vel[0] - v0*N + v0new*N
                self.vel[1] = self.vel[1] - v1*N + v1new*N

        circleR = 10.
        for i in range(0,2) :
            xi = self.loc[i]
            dist = np.linalg.norm(xi)
            if dist > circleR - r[i] : # 위치 충돌
                penetration = dist - (circleR - r[i])
                N = -xi/dist
                self.loc[i] += 2.*penetration*N
                vi = self.vel[i]
                velPenetration = np.dot(vi, N)
                if  velPenetration < 0 : # 파고드는 속도
                    self.vel[i] = self.vel[i] - 2.0*velPenetration*N;




        # draw code
        for i in range(0, 2):
            self.drawBall(self.loc[i], r[i])

        glBegin(GL_LINE_LOOP)
        for i in range(0,360) :
            radian = 3.141592*i/180.
            c = circleR*math.cos(radian)
            s = circleR*math.sin(radian)
            glVertex3f(c,0.0,s)
        glEnd()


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