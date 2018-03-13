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


array = [4,3,78,4,12,34,23,90,13,14]


def bsort(a) :

    for i in range(0, len(a)-1) :
        for j in range(i, len(a)-1) :
            if a[j] > a[j+1] :
                temp = a[j]
                a[j] = a[j+1]
                a[j+1] = temp

    return a

#sorted = bsort(array)
s = sorted(array)
print(s)
print(array)

```