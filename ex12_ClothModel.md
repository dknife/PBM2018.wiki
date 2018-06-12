#### Spring.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import math
import numpy as np

class Spring :

    def __init__(self, p0, p1):
        self.p0 = p0
        self.p1 = p1
        self.l0 = 1.0
        self.k  = 1.0

    def setL0(self, l0):
        self.l0 = l0

    def setK(self, k):
        self.k = k



    def draw(self):
        p0 = self.p0.loc
        p1 = self.p1.loc
        glDisable(GL_LIGHTING)
        glColor3f(0, 0, 0)
        glBegin(GL_LINES)
        glVertex3f(p0[0], p0[1], p0[2])
        glVertex3f(p1[0], p1[1], p1[2])
        glEnd()
        glEnable(GL_LIGHTING)


    def addForce(self):  # 입자 0에 작용하는 힘
        p0 = self.p0.loc
        p1 = self.p1.loc
        v0 = self.p0.vel
        v1 = self.p1.vel

        Cd = 5.0
        dampingForce = Cd * (v1 - v0)

        dir = p1-p0
        d   = np.linalg.norm(dir)
        forceScale = self.k*(d-self.l0)
        dir = dir/d

        force = forceScale*dir + dampingForce

        self.p0.addForce(force)
        self.p1.addForce(-force)

```

#### Particle.py
``` python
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
        self.colPlane = None #np.array([0., 1., 0., 0.])

        return

    def draw(self):
        glPushMatrix()
        glTranslatef(self.loc[0], self.loc[1], self.loc[2])
        glutSolidSphere(self.radius, 25, 25)
        glPopMatrix()

    def set(self, loc, vel=np.array([0., 0., 0.])):
        self.loc = loc
        self.vel = vel

    def setColPlane(self, N, d):
        self.colPlane = np.array([0,0,0,0.])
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

    def computeForce(self, other):
        l0 = self.loc
        l1 = other.loc
        m0 = self.mass
        m1 = other.mass
        dir = l1-l0
        r   = np.linalg.norm(dir)
        dir = dir/r
        G = 30.5
        force = (G * m1*m0 / (r**2.0)) *dir
        return force



    def colHandlePair(self, other):
        l0 = self.loc
        l1 = other.loc
        m0 = self.mass
        m1 = other.mass
        v0 = self.vel
        v1 = other.vel
        r0 = self.radius
        r1 = other.radius
        R = r0+r1

        N = l0 - l1
        dist = np.linalg.norm(N)
        N = N/dist

        e = 0.1;

        if dist < R : # collision
            penetration = R - dist
            l0 += (0.5+0.5*e)*penetration * N
            l1 -= (0.5+0.5*e)*penetration * N
            # 속도가 서로 파고 드는가?
            Vrel = v0 - v1
            if np.dot(Vrel, N) < 0:
                # 충돌 처리 (속도 갱신)
                M = m0 + m1
                vp0 = np.dot(N, v0)
                vp1 = np.dot(N, v1)


                J = (1 + e) * (vp1 - vp0) * m0 * m1 / (m0 + m1)

                v0new =  J / m0 + vp0;
                v1new = -J / m1 + vp1;

                self.vel = self.vel - vp0 * N + v0new * N
                other.vel = other.vel - vp1 * N + v1new * N





    def colHandle(self):

        if self.colPlane is None :
            return

        N = np.array([self.colPlane[0], self.colPlane[1], self.colPlane[2]])
        d = self.colPlane[3]
        p0 = d*N

        u = self.loc - p0

        penetration = -np.dot(u,N)
        e = 0.0

        if penetration > -self.radius : # 중심이 평면을 뚫고 들어갔다.
            penetration += self.radius
            self.loc += (1+e)*penetration*N
            penVel = -np.dot(self.vel, N)
            if penVel > 0 :
                self.vel = self.vel + (1.+e)*penVel*N

```

#### Cloth.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import math
import numpy as np

import Particle
import Spring

class Cloth:

    def __init__(self, nW, nH):
        self.particle = []
        self.spring = []
        self.nW = nW
        self.nH = nH

        for i in range(nW*nH) :
            self.particle.append(Particle.Particle())

        # horizontal springs
        for i in range(nH) :
            for j in range(nW-1) :
                self.spring.append(
                    Spring.Spring(self.particle[nW*i + j],
                                  self.particle[nW*i +j+1])
                )

        # vertical springs
        for i in range(nW) :
            for j in range(nH-1) :
                self.spring.append(
                    Spring.Spring(self.particle[nW*j + i],
                                  self.particle[nW*(j+1) + i])
                )


    def initObject(self):
        for i in range(self.nW*self.nH) :
            l = np.array([ float(i%self.nW), float(self.nH), int(i/self.nW) ])
            self.particle[i].set(l)


        for p in self.particle :
            p.setColPlane(np.array([0., 1.0, 0.0]), 0.0)
            p.setGravity(np.array([0., -9.8, 0.0]))

        for s in self.spring :
            s.setL0(1.0)
            s.setK(5000.0)

    def simulate(self, dt):


        for p in self.particle :
            p.resetForce()

        for s in self.spring:
            s.addForce()

        for i in range(1, self.nW*self.nH) :
            if i is not self.nW-1 :
                self.particle[i].simulate(dt)
                self.particle[i].colHandle()



    def draw(self):

        for s in self.spring:
            s.draw()

```

#### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import numpy as np
import math

import Particle
import Spring
import Cloth

from TUGameEngine import TUGame


def myRand(start, end) :
    interval = end - start
    return start + interval * random.random()



class myGame(TUGame.Game) :



    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.cloth = Cloth.Cloth(20,20)

        self.initObjects()
        self.cameraAt(np.array([10.,10.,30.]), np.array([10.,10.,0.]))


    def initObjects(self):

        self.cloth.initObject()

        return



    def frame(self):

        maxDT = 0.003

        dt = self.getDt()
        if dt > maxDT :
            dt = maxDT



        super().frame()

        # 현재 스프링 길이 l

        self.cloth.simulate(dt)
        self.cloth.draw()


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