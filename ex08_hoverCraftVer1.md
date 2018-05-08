### main.py

``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
import math
import numpy as np

from TUGameEngine import TUGame

def local2global(angle, vec) :
    c = math.cos(angle)
    s = math.sin(angle)
    x = c*vec[0] -s*vec[1]
    y = s*vec[0] +c*vec[1]
    return np.array([x,y,0.0])

def rad2deg(rad) :
    return 180.0*(rad/3.141592)

def deg2rad(deg) :
    return 3.141592*(deg/180.0)


class rigidObj :

    def __init__(self):

        # 선 운동
        self.loc = np.array([2.5,0.5,0.])
        self.vel = np.array([0.,0.,0.])
        self.acc = np.array([0.,0.,0.])
        self.mass = 1.0;

        # 회전 운동
        self.angle = 3.14/4.0 # radian
        self.aVel = 0.
        self.aAcc = 0.
        self.I = 2.0*self.mass/3.


        self.engines = [False,False,False,False]
        self.engineLoc = np.array([[-1.,1.,0.],[1.,1.,0.],[-1.,-1.,0.],[1.,-1.,0.]])
        self.engineForce = np.array([[1.,0.,0.],[-1.,0.,0.],[0.,3.,0.],[0.,3.,0.]])
        print(self.engineLoc[0])

        return

    def show(self):
        glColor3f(1,0,0)
        glPushMatrix()
        glTranslatef(self.loc[0], self.loc[1], self.loc[2])
        glRotatef(rad2deg(self.angle), 0.,0.,1.)

        # 본체
        glBegin(GL_QUADS)
        glVertex2f(-1, 1)
        glVertex2f(-1,-1)
        glVertex2f( 1,-1)
        glVertex2f( 1, 1)
        glEnd()
        # 엔진
        for i in range(4) :
            if self.engines[i] is True :
                glLineWidth(5)
                glColor3f(1,1,0)
                glPushMatrix()
                L = self.engineLoc[i]
                F = self.engineForce[i]
                glTranslatef(L[0], L[1], L[2])
                glBegin(GL_LINES)
                glVertex3f(0,0,0)
                glVertex3f(-F[0], -F[1], -F[2])
                glEnd()
                glPopMatrix()
                glLineWidth(1)

        glPopMatrix()

    def simulate(self, dt):

        # 힘 계산
        self.acc = np.array([0.,0.,0.])
        for engine in range(4) :
            if self.engines[engine] is True :
                force = local2global(self.angle, self.engineForce[engine])
                self.acc += force/self.mass

        # 선운동 수치 적분
        self.vel += self.acc * dt
        self.loc += self.vel * dt

        # 토크 계산
        self.aAcc = 0.
        for engine in range(4) :
            if self.engines[engine] is True :
                torque = np.cross(self.engineLoc[engine],
                                  self.engineForce[engine])
                self.aAcc += torque[2]/self.I


        # 회전운동 수치적분
        self.aVel += self.aAcc * dt
        self.angle += self.aVel * dt

    def engineSwitch(self, swNo):
        idx = swNo - 1
        if idx < 0 or idx > 3 :
            return
        if self.engines[idx] is True :
            self.engines[idx] = False
        else :
            self.engines[idx] = True

class myGame(TUGame.Game) :


    def __init__(self, w, h, title):
        super().__init__(w,h,title)

        self.myObj = rigidObj()

        self.initObjects()

        self.cameraAt([0.,0.,25.], [0.,0.,0.], [0.,1.,0.])
        self.cam.setLens(60, 1, 0.1, 2000.)


        #self.setBackground("bg_cosmos.jpg")


    def initObjects(self):

        return


    def frame(self):
        dt = self.getDt()

        super().frame()

        self.myObj.simulate(dt)
        self.myObj.show()

        super().afterFrame()


game = myGame(500,500, b"2D Rigid")
game.grid(True)
game.rotateGrid(90, [1,0,0])

def key(k, x,y) :

    if k is b' ' :
        if game.timer.timerRunning :
            game.timerStop()
        else :
            game.timerStart()
    elif k is b'r':
        game.timerReset()
        game.initObjects()

    elif k is b'1':
        game.myObj.engineSwitch(1)
    elif k is b'2':
        game.myObj.engineSwitch(2)
    elif k is b'3':
        game.myObj.engineSwitch(3)
    elif k is b'4':
        game.myObj.engineSwitch(4)


def draw() :
    game.frame()

game.start(draw, key)

```

### TUGameEngine Subdirectory

#### TUGame.py

``` python
import time
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from TUGameEngine.Camera import *
from TUGameEngine.Lighting import *
from TUGameEngine.Timer import *
from TUGameEngine.Scene import *
from TUGameEngine.Background import *

class Graphics:
    def drawGrid(self, numberOfLines, angle=0, axis=[1,0,0]):
        glPushMatrix();
        glRotatef(angle, axis[0], axis[1], axis[2]);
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
        glPopMatrix();

    def drawBall(self, pos, radius=1.0):
        glPushMatrix()
        glTranslatef(pos[0], pos[1], pos[2])
        glutSolidSphere(radius, 20, 20)
        glPopMatrix()


class Game:
    def __init__(self, w, h, title):
        self.cam = Camera(60., 1.0, 0.1, 1000.0)
        self.cam.setPos([10,10,10], [0,0,0])
        self.timer = Timer()
        self.gridMode = False
        self.gridAngle = 0
        self.gridAxis = [1,0,0]

        self.graphics = Graphics()
        self.lighting = Lighting()
        self.scene = Scene()
        self.background = Background()



        glutInit(sys.argv)
        glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
        glutInitWindowSize(w, h)
        glutInitWindowPosition(100, 100)
        glutCreateWindow(title)
        glClearColor(0.25, 0.25, 0.25, 1.0)
        glEnable(GL_DEPTH_TEST)
        self.lighting.LightSet()


    def setBackground(self, filename):
        self.background.loadImage(filename)


    def reshape(self, w, h):
        self.cam.setAsp(w,h)
        glViewport(0,0, w,h)

    def grid(self, option):
        self.gridMode = option

    def rotateGrid(self, angle, axis):
        self.gridAngle = angle
        self.gridAxis = axis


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

        self.cam.applyCamera(self.background)

        self.lighting.LightPosition()
        if self.gridMode :
            self.graphics.drawGrid(100, self.gridAngle, self.gridAxis)

    def afterFrame(self):

        self.scene.draw()
        glFlush()

    def start(self, displayCallback, keyCallback):
        glutDisplayFunc(displayCallback)
        glutIdleFunc(displayCallback)
        glutKeyboardFunc(keyCallback)
        glutReshapeFunc(self.reshape)
        glutMainLoop()

    def drawBall(self, pos, radius=1.0):
        self.graphics.drawBall(pos, radius)

    def cameraAt(self, eye, target, up=[0,1,0]):
        self.cam.setPos(eye, target, up)

    def addObject(self, name, type):
        obj = VisualObj()
        obj.setNameAndType(name, type)
        self.scene.opaqueChildren.add(obj)
        return obj

    def addSphere(self, name):
        return self.addObject(name, 0)

    def addCube(self, name):
        return self.addObject(name, 1)

    def addTransparentObject(self, name, type):
        obj = VisualObj()
        obj.setNameAndType(name, type)
        self.scene.transChildren.add(obj)
        return obj

    def addTransparentSphere(self, name):
        return self.addTransparentObject(name, 0)


    def addTransparentCube(self, name):
        return self.addTransparentObject(name, 1)
```

#### Timer.py

``` python
import time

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
```

#### Scene.py

``` python
import numpy as np
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

class VisualObj :
    def __init__(self):
        self.T = np.array([0., 0., 0.]) # translation
        self.R = np.array([0., 0., 0.]) # yaw, roll, pitch
        self.S = np.array([1., 1., 1.]) # x-, y-, z-scale

        self.col = np.array([1., 1., 1., 1.])
        self.name = b"None"
        self.type = b"None"
        self.children = set([])

    def translate(self, x,y,z):
        self.T = np.array([x,y,z])
    def rotate(self, yaw, pitch, roll):
        self.R = np.array([yaw, pitch, roll])
    def scale(self, x,y,z):
        self.S = np.array([x,y,z])
    def color(self, r, g, b, a=1.0):
        self.col = np.array([r,g,b,a])

    def setNameAndType(self, name, type):
        self.name = name
        self.type = type

    def addChild(self, name, type):
        obj = VisualObj()
        obj.setNameAndType(name, type)
        self.children.add(obj)
        return obj

    def find(self, name):
        if self.name is name :
            return self
        else :
            for e in self.children :
                found = e.find(name)
                if found is not None :
                    return found
        return None

    def drawObject(self):

        glColor4fv(self.col)
        glPushMatrix()

        if self.type is 0 :
            glTranslatef(self.T[0], self.T[1], self.T[2])
            glRotatef(self.R[0], 0, 1, 0) # yaw
            glRotatef(self.R[1], 0, 0, 1) # roll
            glRotatef(self.R[2], 1, 0, 0) # pitch
            glPushMatrix()
            glScalef(self.S[0], self.S[1], self.S[2])
            glutSolidSphere(1.0, 20, 20)
            glPopMatrix()

        elif self.type is 1 :
            glTranslatef(self.T[0], self.T[1], self.T[2])
            glRotatef(self.R[0], 0, 1, 0)  # yaw
            glRotatef(self.R[1], 0, 0, 1)  # roll
            glRotatef(self.R[2], 1, 0, 0)  # pitch
            glPushMatrix()
            glScalef(self.S[0], self.S[1], self.S[2])
            glutSolidCube(1.0)
            glPopMatrix()

        for child in self.children :
            child.drawObject()

        glPopMatrix()


class Scene :
    def __init__(self):
        self.lights = set([])
        self.opaqueChildren = set([])
        self.transChildren = set([])

    def addObject(self, name, type):
        obj = VisualObj()
        obj.setNameAndType(name, type)
        self.opaqueChildren.add(obj)
        return obj

    def addTransparentObject(self, name, type):
        obj = VisualObj()
        obj.setNameAndType(name, type)
        self.transChildren.add(obj)
        return obj

    def find(self, name):
        for obj in self.opaqueChildren:
            found = obj.find(name)
            if found is not None :
                return found

        for obj in self.transChildren:
            found = obj.find(name)
            if found is not None:
                return found

        return None


    def draw(self):

        glEnable(GL_LIGHTING)
        glPushMatrix()
        for obj in self.opaqueChildren :
            obj.drawObject()

        glEnable(GL_BLEND)
        glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)
        for obj in self.transChildren :
            obj.drawObject()
        glDisable(GL_BLEND)
        glPopMatrix()
```

#### Lighting.py

``` python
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
        self.Lpos = [1,1,0.2,0]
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


```

#### Camera.py

``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from TUGameEngine.Background import *
class Camera:

    def __init__(self, fov=60.0, asp=1.0, near=0.1, far=1000.0):
        self.fov = fov
        self.asp = asp
        self.near = near
        self.far = far
        self.eye = [10, 1, 1]
        self.target = [0, 0, 0]
        self.up = [0, 1, 0]



    def applyCamera(self, background):
        if background is not None :
            glDepthMask(GL_FALSE)
            glMatrixMode(GL_PROJECTION)
            glLoadIdentity()
            glMatrixMode(GL_MODELVIEW)
            glLoadIdentity()
            background.draw()

        glDepthMask(GL_TRUE)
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
```

#### Background.py

``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *


# install Pilllow package, then you can use PIL
from PIL import Image
import numpy as np

class Background :
    def __init__(self):
        self.img = None
        self.img_data = None
        self.tex = 0

    def loadImage(self, filename):
        self.img = Image.open(filename)
        self.img_data = np.array(list(self.img.getdata()), np.uint8)

        self.tex = glGenTextures(1)

        glBindTexture(GL_TEXTURE_2D, self.tex)
        glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, self.img.size[0], self.img.size[1], 0, GL_RGB, GL_UNSIGNED_BYTE, self.img_data)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST)



    def draw(self):
        if self.img is None :
            return

        glEnable(GL_TEXTURE_2D)
        glDisable(GL_LIGHTING)
        glColor3f(1,1,1)
        glBindTexture(GL_TEXTURE_2D, self.tex)
        glBegin(GL_QUADS)
        glTexCoord2fv([0, 1])
        glVertex2fv([-1, -1])
        glTexCoord2fv([1, 1])
        glVertex2fv([1, -1])
        glTexCoord2fv([1, 0])
        glVertex2fv([1, 1])
        glTexCoord2fv([0, 0])
        glVertex2fv([-1, 1])
        glEnd()

        glDisable(GL_TEXTURE_2D)
        glEnable(GL_LIGHTING)


```