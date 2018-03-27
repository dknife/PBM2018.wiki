### main.py

``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import time
import numpy as np

import TUGame
import random

class myGame(TUGame.Game) :
    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.loc = []
        self.vel = []
        for i in range(0,1000) :
            self.loc.append(np.array([0,10,0]))
            self.vel.append(np.array([
                60.0*(random.random()-0.5),
                random.random()*30,
                60.0 * (random.random() - 0.5)]))

        self.cameraAt([50,20,50], [0,0,0])

    def frame(self):

        dt = self.getDt()

        super().frame()
        # your code here

        g = np.array([0.0,-90.8,0.0])
        wind = np.array([100.0, 0,0])
        # collision detection and handling
        epsilon = 0.9

        # numerical integration
        random.seed(1)
        for i in range(0,1000) :
            self.vel[i] = self.vel[i] + (g+wind)*dt
            self.loc[i] = self.loc[i] + self.vel[i]*dt
            glColor3f(random.random(), random.random(), random.random())
            self.drawBall(self.loc[i])

        # collision detection and handling
        for i in range(0, 1000):
            if self.loc[i][1] < 0.0:
                self.loc[i][1] *= -epsilon
                if self.vel[i][1] < 0.0:
                    self.vel[i][1] *= -epsilon;



        super().afterFrame()

game = myGame(500,500, b"Hello My World")
game.grid(True)

def key(k, x,y) :
    game.timerStart()
def draw() :
    game.frame()

game.start(draw, key)

```

### TUGame.py

``` python
import time

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *


class Graphics:
    def drawGrid(self, numberOfLines):
        glColor3f(0.5, 0.5, 0.5)
        for x in range(0, numberOfLines):
            glBegin(GL_LINES)
            glVertex3f(x-numberOfLines/2.0, 0, -numberOfLines/2.0)
            glVertex3f(x-numberOfLines/2.0, 0, numberOfLines/2.0)
            glEnd()

        for z in range(0, numberOfLines):
            glBegin(GL_LINES)
            glVertex3f(-numberOfLines/2.0, 0, z-numberOfLines/2.0)
            glVertex3f(numberOfLines/2.0, 0, z-numberOfLines/2.0)
            glEnd()

    def drawBall(self, pos):
        glPushMatrix()
        glTranslatef(pos[0], pos[1], pos[2])
        glutWireSphere(1.0, 10, 10)
        glPopMatrix()


class Timer:

    def __init__(self):
        self.dt = -1.0
        self.et = 0.0
        self.currentTime = 0.0
        self.lastTime = 0.0
        self.timerRunning = False

    def isTimerOn(self):
        if self.dt > 0:
            return True
            return False

    def start(self):
        if self.timerRunning is not True:
            self.currentTime = time.clock()
            self.lastTime = self.currentTime

        self.timerRunning = True

    def stop(self):
        self.timerRunning = False


    def getDt(self):
        if self.timerRunning is not True :
            return 0.0

        self.currentTime = time.clock()
        self.dt = self.currentTime - self.lastTime
        self.lastTime = self.currentTime
        self.et += self.dt
        return self.dt

    def getEt(self):
        self.getDt()
        return self.et

class Camera:


    def __init__(self, fov=60.0, asp=1.0, near=0.1, far=1000.0):
        self.fov = fov
        self.asp = asp
        self.near = near
        self.far = far
        self.eye = [1, 1, 1]
        self.target = [0, 0, 0]
        self.up = [0, 1, 0]



    def applyCamera(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        gluPerspective(self.fov, self.asp, self.near, self.far)
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        gluLookAt(self.eye[0],self.eye[1],self.eye[2], self.target[0], self.target[1], self.target[2], self.up[0], self.up[1], self.up[2])

    def setLens(self, fov, asp, near, far):
        self.fov = fov
        self.asp = asp
        self.near = near
        self.far = far

    def setPos(self, eye, target, up=[0,1,0]):
        self.eye = eye
        self.target = target
        self.up = up

    def setAsp(self, w, h):
        self.asp = w/h

class Game:
    def __init__(self, w, h, title):
        self.cam = Camera(60., 1.0, 0.1, 1000.0)
        self.cam.setPos([10,10,10], [0,0,0])
        self.timer = Timer()
        self.gridMode = False
        self.graphics = Graphics()

        glutInit(sys.argv)
        glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
        glutInitWindowSize(w, h)
        glutInitWindowPosition(100, 100)
        glutCreateWindow(title)
        glClearColor(0.25, 0.25, 0.25, 1.0)

    def reshape(self, w, h):
        self.cam.setAsp(w,h)
        glViewport(0,0, w,h)

    def grid(self, option):
        self.gridMode = option

    def timerStart(self):
        self.timer.start()

    def timerStop(self):
        self.timer.stop()

    def getDt(self):
        return self.timer.getDt()

    def getEt(self):
        return self.timer.getEt()

    def frame(self):
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
        self.cam.applyCamera()

        if self.gridMode :
            self.graphics.drawGrid(100)


    def afterFrame(self):
        glFlush()

    def start(self, displayCallback, keyCallback):
        glutDisplayFunc(displayCallback)
        glutIdleFunc(displayCallback)
        glutKeyboardFunc(keyCallback)
        glutReshapeFunc(self.reshape)
        glutMainLoop()

    def drawBall(self, pos):
        self.graphics.drawBall(pos)

    def cameraAt(self, eye, target, up=[0,1,0]):
        self.cam.setPos(eye, target, up)
```