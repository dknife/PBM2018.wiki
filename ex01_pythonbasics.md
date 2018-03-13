[물리기반모델링 홈으로](https://github.com/dknife/PBM2018/wiki)

``` python


a = 5
b = 6
print(a, b, a+b)

a = 5.5
b = 6.6
print(a, b, a+b)

a = [1,2,3,4,5]
print(a)

print(a[0]+a[2])

### for statement

for i in range(0,5,2) :
    print(a[i])

for n in a :
    print(n)

i = 0
while i < 5 :
    print(a[i])
    i += 1

### if
for n in a:
    if n>3 :
        print(n)
    elif n==3 :
        print("three")
    else :
        print("-")


### function

def add(a, b) :
    return a + b


print(100, 200, add(100,200))
```