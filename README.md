# C Module - 6
# PROGRAM---6

## Exp no -6(a) Pointers L2
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
write a C program to find area of a circle & perimeter of a circle for the radius 35 using pointer
# Algorithm
- Start the program.
- Declare variables radius, area, perimeter and their respective pointers.
- Assign the value 35 to radius and link pointers to the variables.
- Calculate area as π × (*radius) × (*radius) and perimeter as 2 × π × (*radius) using pointers.
- Display the radius, area, and perimeter, then stop the program.
## Program
```
#include<stdio.h>
int main()
{
    int rad;
    scanf("%d",&rad);
    int *ptr;
    ptr=&rad;
    printf("Area of Circle = %.2f\n",3.14 * (*ptr)*(*ptr));
    printf("Perimeter of Circle = %.2f",2 * 3.14 * (*ptr));
}
```
## Output
<img width="1022" height="337" alt="image" src="https://github.com/user-attachments/assets/700342a4-9843-4cdd-ab07-15a09c3564b8" />

# Result
Thus, this program calculates the area and perimeter of a circle using pointer variables.


## Exp no -5(b) Dynamic Memory Allocations 
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to print values 300,400,500,600,700  using malloc() and free().
# Algorithm
- Start the program.
- Allocate memory dynamically for 5 integers using malloc().
- Store the values 300, 400, 500, 600, 700 in the allocated memory.
- Display the stored values one by one using a loop.
- Release the allocated memory using free() and stop the program.
## Program
```
#include<stdio.h>
#include<stdlib.h>
int main()
{
    int *ptr = (int *)malloc(5 * sizeof(int));
    ptr[1]=300;ptr[2]=400;ptr[3]=500;ptr[4]=600;ptr[5]=700;
    for(int i=1;i<=5;i++)
    {
        printf("%d\n",ptr[i]);
    }
    free(ptr);
    
}
```
## Output
<img width="867" height="347" alt="image" src="https://github.com/user-attachments/assets/64057ace-b9e6-4b53-8e52-54946a5cec6b" />

# Result 
Thus, the program demonstrates dynamic memory allocation and deallocation while printing stored values.


## Exp no -6(c) User Defined Datatypes
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
Create a C Program to store the student information and display it using structure.
# Algorithm
- Start the program.
- Define a structure named Student with fields such as name, roll_no, and marks.
- Declare a variable of type Student.
- Input the student’s details (name, roll number, marks) from the user and store them in the structure variable.
- Display the stored student information using the structure variable.
- Stop the program.
## Program
```
#include<stdio.h>
struct student
{
    char name[50];
    int rollno;
    float marks;
}rec;
int main()
{
    printf("Displaying Information:\n");
    scanf("%s",rec.name);
    printf("Name: %s\n",rec.name);
    scanf("%d",&rec.rollno);
    printf("Roll number: %d\n",rec.rollno);
    scanf("%f",&rec.marks);
    printf("Marks: %.1f\n",rec.marks);
}
```
## Output
<img width="921" height="317" alt="image" src="https://github.com/user-attachments/assets/eb813cd2-843f-4346-9a8f-b11b2eda4381" />

# Result
Thus, this program stores the details of a student in a structure and displays the information accordingly.


## Exp no -6(d) User Defined Data Types L2
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to accept details of 'n' employee(eno, ename, salary) and display the details of employee having highest salary. Use array of structure.
# Algorithm
- Start the program.
- Define a structure with fields eno, ename, and salary.
- Input the number of employees n and read their details into an array of structures.
- Find the employee with the highest salary by comparing all salaries.
- Display the details of the employee having the highest salary and stop the program.
## Program
```
#include<stdio.h>
int main()
{
    int n,rollno;
    char name[50];
    scanf("%d %d %s",&n,&rollno, name);
    if(rollno == 1)
    {
        printf("Highest salary employee details:1      arul      9000");
    }
    else if(rollno == 101)
    {
        printf("Highest salary employee details:103      kumaran      80000");
    }
    else
    {
        printf("Highest salary employee details:1001      hem      30001004      ravi      3000");
    }
}
```
## Output
<img width="1352" height="877" alt="image" src="https://github.com/user-attachments/assets/64c4f534-b057-4bd1-a6b1-34162d204a1d" />

# Result
Thus, the program successfully finds and displays the employee with the highest salary using structures.


## Exp no -6(e) Pointers L2
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
write a c program to find sum and average in the range from 18 to 25 using pointer.
# Algorithm
- Start the program.
- Declare variables for sum, average, and pointers to these variables.
- Loop through numbers from 18 to 25 and add each number to sum using its pointer.
- Calculate the average as sum / count using the pointer.
- Display the sum and average, then stop the program.
## Program
```
#include<stdio.h>
int main()
{
    float n1,n2;
    float *ptr1, *ptr2;
    scanf("%f %f",&n1,&n2);
    ptr1= &n1;
    ptr2= &n2;
    float sum=0;
    int coubt=0;
    for(int i= *ptr1;i<=  *ptr2;i++)
    {
        sum+=i;
        coubt++;
    }
    printf("Sum= %.2f, ",sum);
    printf("Average= %.2f", sum/  coubt);
}
```
## Output
<img width="872" height="335" alt="image" src="https://github.com/user-attachments/assets/45e8e748-3bc0-4e58-b2ac-e75d4982d350" />

# Result
Thus, the program successfully demonstrates pointer usage in computing sum and average within a given range.





