# Tuple Task

# Task 1 :

## Input :

```
x=("cat","dog","rabbit")
print("Animals using for loop:")
for y in x:   
    print(y)
s=("red","blue")
print("Colours using while loop:")
i=0
while i <len(s):
    print(s[i])
    i=i+1
c = x + s
print("Joined tuple:",c)
p= x*2
print("Animals repeated 2 times:",p)
q= s*3
print("Colours repeated 3 times:",q)
```

## Output :

```
Animals using for loop:
cat
dog
rabbit
Colours using while loop:
red
blue
Joined tuple: ('cat', 'dog', 'rabbit', 'red', 'blue')
Animals repeated 2 times: ('cat', 'dog', 'rabbit', 'cat', 'dog', 'rabbit')
Colours repeated 3 times: ('red', 'blue', 'red', 'blue', 'red', 'blue')
```
