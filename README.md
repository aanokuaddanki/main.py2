# main.py2
# function definition
def giveResult(s1,s2,s3):
    if s1<s2:
        print("Good")
    elif s1>=s2 and s1<=s3:
        print ("Best")
    elif s1>s3:
        print ("can do better")
    else:
        print("Nothing")
    
#Driver code
s1,s2,s3=map(int,input().split())
giveResult(s1,s2,s3)
    
        
