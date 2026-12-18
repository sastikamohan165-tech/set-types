# set-types
#all set methods
seta ={10,20,30,40}
setb ={30,40,50,60}
seta.add(70)
print(seta)
setb.update([80,90])
print(setb)
seta.remove(20)
print(seta)
setb.discard(100)
print(setb)
setc=seta.copy()
print(seta)
setb.pop()
print(setb)
print(seta|setb)
print(seta&setb)
print(seta-setb)
print(seta^setb)
print(seta.issubset(setb))
print(seta.issuperset(setb))
print(seta.isdisjoint(setb))
seta.clear()
print(len(seta))
print(setc)
#Remove duplicates from a list.
h = [10,20,30,20,40]
print(set(h))

#Count the unique words in a sentence.
a=input("enter a word:")
b=a.split()
unique=set(b)
print(unique)
print(len(unique))

#Find the common elements of two lists.
a={10,20,30}
b={20,30,40}
print(a&b)

#Find the vowels present in a string.
string=input("enter a word:")
vowels=['a','e','i','o','u']
for ch in string:
    if ch in vowels:
        print(ch)

#Check whether all characters in a string are unique.
a=input("enter a string:")
if len(a)==len(set(a)):
    print("all characters are unique")
else:
    print("characters are not unique")
    
#Find the missing number in a list from 1 to n.
n=int(input())
a=map(int,input().split())
for i in range(1,n+1):
    if i not in a:
        print(i)
        
#Find the first repeated element in a list.
a={10,20,30,20,40}
b=set()
for i in a:
    if i in b:
        print(a)
        break
    b.add(i)
    
#Check whether a string is a pangram.
s = input("Enter a sentence: ").lower()
if len(set(s) & set("abcdefghijklmnopqrstuvwxyz")) == 26:
    print("Pangram")
else:
    print("Not a Pangram")
