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

        self.initObjects()

        self.cameraAt([50,20,50], [0,0,0])

    def initObjects(self):
        self.loc = []
        self.vel = []
        for i in range(0, 500):
            self.loc.append(np.array([0, 10, 0]))
            self.vel.append(np.array([
                60.0 * (random.random() - 0.5),
                random.random() * 30,
                60.0 * (random.random() - 0.5)]))

    def frame(self):

        dt = self.getDt()

        super().frame()
        # your code here

        g = np.array([0.0,-90.8,0.0])
        wind = np.array([30.0, 0,0])
        # collision detection and handling
        epsilon = 0.9

        # numerical integration
        random.seed(1)
        for i in range(0,500) :
            self.vel[i] = self.vel[i] + (g+wind)*dt
            self.loc[i] = self.loc[i] + self.vel[i]*dt
            glColor3f(random.random(), random.random(), random.random())
            self.drawBall(self.loc[i])

        # collision detection and handling
        for i in range(0, 500):
            if self.loc[i][1] < 0.0:
                self.loc[i][1] *= -epsilon
                if self.vel[i][1] < 0.0:
                    self.vel[i][1] *= -epsilon;



        super().afterFrame()

game = myGame(500,500, b"Hello My World")
game.grid(True)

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

### TUGame.py

``` python
import time

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

class Lighting:
    def __init__(self):
        self.Ld = [1., 1., 1., 1.]
        self.Ls = [1., 1., 1., 1.]
        self.La = [0., 0., 0., 1.]
        self.Md = [1., 1., 1., 1.]
        self.Ms = [1., 1., 1., 1.]
        self.Ma = [0., 0., 0., 1.]
        self.Lpos = [1,1,1,0]
        self.shininess = [50]


    def LightSet(self):
        glEnable(GL_LIGHTING)
        glEnable(GL_LIGHT0)
        glEnable(GL_COLOR_MATERIAL)
        glLightfv(GL_LIGHT0, GL_DIFFUSE, self.Ld)
        glLightfv(GL_LIGHT0, GL_SPECULAR, self.Ls)
        glLightfv(GL_LIGHT0, GL_AMBIENT, self.La)
        #glMaterialfv(GL_FRONT, GL_DIFFUSE, self.Md)
        glMaterialfv(GL_FRONT, GL_SPECULAR, self.Ms)
        glMaterialfv(GL_FRONT, GL_AMBIENT, self.Ma)
        glMaterialfv(GL_FRONT, GL_SHININESS, self.shininess)
    def LightPosition(self):
        glLightfv(GL_LIGHT0, GL_POSITION, self.Lpos)

    def SetLightPos(self, pos):
        self.Lpos = pos



class Graphics:
    def drawGrid(self, numberOfLines):
        glDisable(GL_LIGHTING)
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
        glEnable(GL_LIGHTING)

    def drawBall(self, pos):
        glPushMatrix()
        glTranslatef(pos[0], pos[1], pos[2])
        glutSolidSphere(1.0, 20, 20)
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


    def reset(self):
        self.dt = -1.0
        self.et = 0.0
        self.currentTime = 0.0
        self.lastTime = 0.0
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
        self.lighting = Lighting()

        glutInit(sys.argv)
        glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
        glutInitWindowSize(w, h)
        glutInitWindowPosition(100, 100)
        glutCreateWindow(title)
        glClearColor(0.25, 0.25, 0.25, 1.0)
        glEnable(GL_DEPTH_TEST)
        self.lighting.LightSet()


    def reshape(self, w, h):
        self.cam.setAsp(w,h)
        glViewport(0,0, w,h)

    def grid(self, option):
        self.gridMode = option

    def timerStart(self):
        self.timer.start()

    def timerStop(self):
        self.timer.stop()

    def timerReset(self):
        self.timer.reset()


    def getDt(self):
        return self.timer.getDt()

    def getEt(self):
        return self.timer.getEt()

    def frame(self):
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
        self.cam.applyCamera()
        self.lighting.LightPosition()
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