# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:

Program-1
 1. Get the input matrix using np.array()
 2. Find the 1-norm of the matrix using np.linalg.norm()
 3. Print the norm of the matrix in two decimal places.
	

Program-2
 
 1. Get the input matrix using np.array()
 2. Find the 2-norm of the matrix using np.linalg.norm()
 3. Print the norm of the matrix in two decimal places.

Program-3
1. Get the input matrix using np.array()   
2. Find the Infinity-norm of the matrix using np.linalg.norm()
3. Print the norm of the matrix in two decimal places.

## Program:

# 1-Norm matrix
```
# Register No:212224230032
# Developed By:BARANI SS
import numpy as np
arr=np.array(eval(input()))
result=np.linalg.norm(arr,1)
print(round(result))

```


# 2-Norm of a Matrix
```
Developed by: BARANI SS
RegisterNumber: 242224230032

import numpy as np
arr=np.array(eval(input()))
r=np.linalg.norm(arr,2)
print(round(r,2))

```
# Infinity Norm of a Matrix

```
Developed by:BARANI SS
RegisterNumber: 242224230032  

import numpy as np
arr=np.array(eval(input()))
r=np.linalg.norm(arr,np.inf)
print(round(r,2))


```
## Output:

### 1-Norm of a Matrix

<img width="1188" height="778" alt="Screenshot 2025-09-30 142629" src="https://github.com/user-attachments/assets/914a1f0e-dcf2-4b06-9344-05ae569ce5a0" />

### 2-Norm of a Matrix
<img width="1183" height="821" alt="Screenshot 2025-09-30 142645" src="https://github.com/user-attachments/assets/1a87d93c-644e-4863-9ded-980e90b93c8d" />


### Infinity Norm of a Matrix
<img width="1189" height="777" alt="Screenshot 2025-09-30 142654" src="https://github.com/user-attachments/assets/319c9b97-9954-4c10-aa5e-e61823dcdd83" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
