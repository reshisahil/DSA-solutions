## 1. reverse an array!!


def rev_array(arr):
n=len(arr)

	  for i in range(n // 2):
	    temp=arr[i]
	    arr[i]=arr[n-i-1]
	    arr[n-i-1]=temp
	  return arr  
  
  if __name__=='__main__':
	  arr=[1,2,3,4,5,6]
	  print(" ".join(map(str, rev_array(arr))))

----
## 2.  find the largest element in an array

def largest_element(arr): 
		largest_element=[0]
	
	for i in range(1, len(arr)):
		 if arr[i] > largest_element: 
		 largest_element=arr[i] 
	 return largest_element
	 
if __name__=='__main__':
	arr=[2,45,67,89,5,4,33,91]
	print(largest_element(arr))




## 3.  find the Second_largest element

def second_largest(arr):

 	 largest_element=arr[0]
  	second_largest=arr[0]

 	 	for i in range(1, len(arr)):
    		if arr[i] > largest_element:
         	 largest_element=arr[i]
 	 	for j in range (1, len(arr)):
    		if arr[j] > second_largest and arr[j] != largest_element:
    		  second_largest=arr[j]
 		 return second_largest     
     

if __name__=='__main__':
	arr=[1,2,3,4,5,6]
	print(second_largest(arr))


---
## 4. check if the array is sorted 

def sorted_array(arr):
    
    n=len(arr)
    for i in range(1,n):
        if arr[i] < arr[i-1]:
            return False
            
    return True
    
    
	if __name__=='__main__':
	  arr=[10,899,47,58]
	  print(sorted_array(arr))

---

## 5.  Remove the duplicates from the sorted array


def removeDuplicates(arr):
	n=len(arr)
	result=[]
		if n<=1:
		return arr

	  for i in range (0, n):
	    if arr[i] != arr[i-1]:
		    result.append(arr[i])
	  return result
	if __name__=='__main__':
	  arr=[1,2,2,2,3,3,4,5,5]
	print(removeDuplicates(arr))


----
## 6. TWO_SUM

def twoSum(arr,target):
  n=len(arr)
	for i in range(n):
		for j in range(i + 1, n):
	          if arr[i] + arr[j] == target:
	              return [i,j]

	  return []        

	if __name__ == "__main__":
    arr = [7,3,4,5,2]
    target = 6
    print(twoSum(arr,target))

---
## 7.  check if the string is palindrome

	def isPalindrome(s):
		left=0
  		right= len(s)-1

		  while left < right :
    	if s[left] != s[right]:
     		return False
    	left += 1
   		 right -=1
	 	 return True

		 s="LEVEL"
		print(isPalindrome(s))
	
					OR

		def isPalindrome(s):
    	return s == s[::-1]
    
		s = "level"
		print(isPalindrome(s))

	```
## 8. MAX & MIN 

	def min_max(arr):
  		minimum=arr[0]
 	 	maximum=arr[0]


  		for i in range(1, len(arr)):
   			 if arr[i] > maximum:
     		 maximum = arr[i]

  		for j in range(1, len(arr)):
   			 if arr[j] < minimum:
    	 	 minimum=arr[j]
  		return minimum, maximum


arr=[32,45,66,67,7,34,65,977]
print(min_max(arr))

	```
## 9. find the 3rd largest number

	def third_largest(arr):
  
   	 largest_element=arr[0]
   	 second_largest=arr[0]
   	 third_largest=arr[0]

   	 for i in range(1, len(arr)):
      if arr[i] > largest_element:
        largest_element=arr[i]

   	 for j in range(1, len(arr)):
      if arr[j] > second_largest and arr[j] != largest_element:
        second_largest=arr[j]

   	 for k in range(1, len(arr)):
      if arr[k] > third_largest and arr[k] != second_largest and arr[k] != largest_element:
        third_largest=arr[k]
   	 return third_largest  
if __name__=='__main__':
  arr=[2,43,42,12,9]
  print(third_largest(arr))

    


---
## 11.  Move all zeroes to end 

		 def zeroes(arr):
  		j=0
	   		 for i in range(len(arr)):
	        	if arr[i] !=0:
	           	 arr[j],arr[i]=arr[i],arr[j]
	            	j+=1
	   		 return arr

		arr=[2,0,4,0,5,6,7,8]
		print(zeroes(arr))


---
## 12.  Rotate elements by k

		def element(arr, k):
   		n = len(arr)
   		result = [0] * n

 		   for i in range(n):
           		new_index = (i + k) % n
        		result[new_index]=arr[i]       
    		return result

		arr=[3,4,5,6]
		print(element(arr,2))  
