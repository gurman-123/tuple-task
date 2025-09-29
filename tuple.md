# Tuple Task

# Task 1

## input:
```
fruits = ("apple","banana","cherry","apple","mango","banana")
print("First fruit :",fruits[0])
print("Last fruit :",fruits[5])
print(fruits[0:3])
t1 = ("grapes","kiwi")
t3 = fruits + t1
print(t3)
tuple1 = ('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi')
tuple2 = tuple1*2
print(tuple2)
tuple1 = ('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi')
print(type(tuple1))
print(tuple1)
x=list(tuple1)
print(type(x))
print(x)
x.append("orange")
tuple1=tuple(x)
print(type(tuple1))
print(tuple1)
```
## output:
```
First fruit : apple
Last fruit : banana
('apple', 'banana', 'cherry')
('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grapes', 'kiwi')
('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi', 'apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi')
<class 'tuple'>
('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi')
<class 'list'>
['apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi']
<class 'tuple'>
('apple', 'banana', 'cherry', 'apple', 'mango', 'banana', 'grape', 'kiwi', 'orange')
```

# Task 2

## Input:
```
student = ("Alice",21,"Computer Science","Delhi")
print("This is name :",student[0])
print("This is city :",student[3])
x=(student)
x=22
print("This is age :",x)
y=list(student)
y.append("python")
student=tuple(y)
print("Add Python :",student)
(s,d,h,x,v)=student
print("unpacked variables :",)
print(s)
print(d)
print(h)
print(x)
print(v)
```
## output:
```
This is name : Alice
This is city : Delhi
This is age : 22
Add Python : ('Alice', 21, 'Computer Science', 'Delhi', 'python')
unpacked variables :
Alice
21
Computer Science
Delhi
python
```

# Task 3

## Input:
```
numbers = (1, 2, 3, 4, 5)
for x in numbers:
    print(x)
letters = ("A", "B", "C")
i=0
while i <len(letters):
    print(letters[i])
    i=i+1
c = numbers+letters
print("Join two tuples :",c)
y = letters*3
print("Repeat letters 3 times :",y)
s = numbers*2
print("Repeat numbers 2 times :",s)
```

## Output:
```
1
2
3
4
5
A
B
C
Join two tuples : (1, 2, 3, 4, 5, 'A', 'B', 'C')
Repeat letters 3 times : ('A', 'B', 'C', 'A', 'B', 'C', 'A', 'B', 'C')
Repeat numbers 2 times : (1, 2, 3, 4, 5, 1, 2, 3, 4, 5)
```
