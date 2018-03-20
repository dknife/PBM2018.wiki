``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import time
import numpy as np
import math

et = 0
dt = -1
currentTime = 0
lastTime=0

def TimerOn() :
    if dt>0 :
        return True
    else :
        return False

def TimerStart():
    global currentTime, lastTime, dt
    if dt<0 :
        currentTime = time.clock()
        lastTime = currentTime

def TimerGetDt():
    global currentTime, lastTime, dt
    currentTime = time.clock()
    dt = currentTime - lastTime
    lastTime = currentTime
    return dt

simulationStart = False

def GLinit() :
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(250, 250)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"OpenGL with Python")

def RegisterCallbacks() :
    glutDisplayFunc(draw)
    glutIdleFunc(draw)
    glutKeyboardFunc(key)

def key(k, x,y) :
    global simulationStart
    simulationStart = True

def drawLine(x,y,z, xx,yy,zz) :
    glBegin(GL_LINES)
    glVertex3f(x,y,z)
    glVertex3f(xx,yy,zz)
    glEnd()



def drawCircle(radius) :
    glBegin(GL_LINE_LOOP)
    for angle in range(0, 360) :
        x = math.cos(3.14159*angle/180.0)*radius
        y = math.sin(3.14159*angle/180.0)*radius
        glVertex3f(x,y,0)
    glEnd()

def drawBall(pos) :
    glPushMatrix()
    glTranslatef(pos[0], pos[1], pos[2])
    glutWireSphere(1.0, 10,10)
    glPopMatrix()

def drawSecondHand(sec) :
    degree = sec*6.0
    glPushMatrix()
    glRotatef(degree, 0,0,-1)
    glBegin(GL_LINES)
    glVertex3f(0,0,0)
    glVertex3f(0,1,0)
    glEnd()
    glPopMatrix()

def draw():
    global et

    if TimerOn() is not True :
        TimerStart()

    if simulationStart :
        dt = TimerGetDt()
        et += dt

    glClear(GL_COLOR_BUFFER_BIT)

    # Lens
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 1000.0)

    # World
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,2, 0,0,0, 0,1,0)

    drawCircle(1)
    drawSecondHand(5.*et/3600.0)
    drawSecondHand(et/60.0)
    drawSecondHand(math.floor(et))

    glFlush()


GLinit()
RegisterCallbacks()
glutMainLoop()

# End of program

```