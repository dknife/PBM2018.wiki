[물리기반모델링 홈으로](https://github.com/dknife/PBM2018/wiki)


``` python

import numpy as np

u = np.array([1, 2, 3])
v = np.array([0.3, 0.4, 0.1])

print(u, v)


print(np.dot(u,v))
print(np.cross(u,v))

uvSum = u + v
print(uvSum)


M = np.array(
    [[3,5,2],
     [1,2,2],
     [3,2,1] ])

print(M)
print(M.dot(u))

Minv = np.linalg.inv(M)
print(Minv)

print(M.dot(Minv))
print(Minv.dot(M))



print("determinant of M = ", np.linalg.det(M))
print("determinant of M = ", np.linalg.det(M.dot(Minv)))




```