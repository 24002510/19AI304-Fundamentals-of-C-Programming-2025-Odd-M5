# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare the function prototype: `void displayArray(int *arr, int size);`
### Step 4:
  In the `main()` function, declare an integer array of size 5 and a loop variable.
### Step 5:
  Prompt the user to enter the required number of integers.
### Step 6:
  Read the integers from the user and store them in the array using a loop.
### Step 7:
  Call the `displayArray` function, passing the array and its size as arguments.
### Step 8:
  Define the function `displayArray(int *arr, int size)` to print the array elements:  
  - Loop through the array using either pointer arithmetic (`*(arr + i)`) or array indexing (`arr[i]`).  
  - Print each element.
### Step 9:
  Return to the `main()` function after displaying the array.
### Step 10:
  Stop
# Program:
#include <stdio.h>

void displayArray(int *arr, int size);

int main() {

int arr[5];

int i;

printf("Enter 5 integers:\n");

for (i = 0; i < 5; i++) {

    scanf("%d", &arr[i]);
}

displayArray(arr, 5);

return 0;
}

void displayArray(int *arr, int size) {

int i;

printf("Array elements are:\n");

for (i = 0; i < size; i++) {

    printf("%d ", *(arr + i));
    
}
}
# Output:
<img width="805" height="280" alt="image" src="https://github.com/user-attachments/assets/b96a41d8-3b08-4811-907d-6f54040ccb5e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
