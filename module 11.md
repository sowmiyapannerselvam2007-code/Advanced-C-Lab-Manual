

EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER
Aim:
To write a C program to create a function to find the greatest number

Algorithm:
1.	Include the necessary header #include <stdio.h>.
2.	Use a series of if and else if statements to compare the values and return the maximum among them.
3.	Declare variables n1, n2, n3, n4, and greater to store user input and the result.
4.	Use scanf to take four integers as input.
5.	Call the max_of_four function with the input integers and store the result in the greater variable
 
Program:
```
#include <stdio.h>

int max_of_four(int n1, int n2, int n3, int n4)
{
    int max = n1;

    if(n2 > max)
    {
        max = n2;
    }

    if(n3 > max)
    {
        max = n3;
    }

    if(n4 > max)
    {
        max = n4;
    }

    return max;
}

int main()
{
    int n1, n2, n3, n4, greater;

    printf("Enter four numbers: ");
    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);

    greater = max_of_four(n1, n2, n3, n4);

    printf("Greatest number = %d", greater);

    return 0;
}
```

Output:
Enter four numbers: 12 45 23 9
Greatest number = 45

Result:
Thus, the program  that create a function to find the greatest number is verified successfully.


 
EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND  XOR COMPARISONS
Aim:
To write a C program to print the maximum values for the AND, OR and XOR comparisons

Algorithm:
1.	Define a function calculate_the_max that takes two integers n and k as parameters.
2.	Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.
3.	Use nested loops to iterate through pairs of integers (i, j) from 1 to n.
4.	Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).
5.	Declare variables n and k to store user input.
6.	Use scanf to take two integers as input.
7.	Call the calculate_the_max function with input values.
 
Program:
```
#include <stdio.h>

void calculate_the_max(int n, int k)
{
    int a = 0, o = 0, x = 0;
    int i, j;

    for(i = 1; i <= n; i++)
    {
        for(j = i + 1; j <= n; j++)
        {
            if((i & j) < k && (i & j) > a)
            {
                a = (i & j);
            }

            if((i | j) < k && (i | j) > o)
            {
                o = (i | j);
            }

            if((i ^ j) < k && (i ^ j) > x)
            {
                x = (i ^ j);
            }
        }
    }

    printf("Maximum AND value = %d\n", a);
    printf("Maximum OR value = %d\n", o);
    printf("Maximum XOR value = %d\n", x);
}

int main()
{
    int n, k;

    printf("Enter values of n and k: ");
    scanf("%d %d", &n, &k);

    calculate_the_max(n, k);

    return 0;
}
```

Output:
<img width="342" height="131" alt="Screenshot 2026-12-31 083230" src="https://github.com/user-attachments/assets/5ed730ec-da3f-4709-847e-ec14ee0c5376" />

Result:
Thus, the program to print the maximum values for the AND, OR and XOR comparisons
is verified successfully.


 
EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS
Aim:
To write a C program to write the logic for the requests

Algorithm:
1.	Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.
2.	Use scanf to take two integers as input for the number of shelves and queries.
3.	Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.
4.	Declare variables k and c to keep track of the book index and the total number of books.
5.	Use a for loop to iterate over the queries.
 
Program:
```
#include <stdio.h>

int main()
{
    int noshel, noque;
    int shelarr[10][10];
    int nobookarr[10] = {0};
    int i, type, x, y, k = 0, c = 0;

    printf("Enter number of shelves and queries: ");
    scanf("%d %d", &noshel, &noque);

    for(i = 0; i < noque; i++)
    {
        printf("Enter query type: ");
        scanf("%d", &type);

        if(type == 1)
        {
            printf("Enter shelf number and book pages: ");
            scanf("%d %d", &x, &y);

            shelarr[x][nobookarr[x]] = y;
            nobookarr[x]++;

            c++;
        }
        else if(type == 2)
        {
            printf("Enter shelf number and book index: ");
            scanf("%d %d", &x, &y);

            printf("Book pages = %d\n", shelarr[x][y]);
        }
        else if(type == 3)
        {
            printf("Enter shelf number: ");
            scanf("%d", &x);

            printf("Number of books = %d\n", nobookarr[x]);
        }
    }

    return 0;
}
```

Output:
<img width="467" height="335" alt="Screenshot 2026-12-31 083503" src="https://github.com/user-attachments/assets/68a3d133-4ce0-40dc-8e49-82b8eabf7fc9" />



Result:
Thus, the program to write the logic for the requests is verified successfully.


 
EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY.
Aim:
To write a C program print the sum of the integers in the array.

Algorithm:
1.	Declare a variable n to store the number of integers.
2.	Use scanf to take an integer n as input.
3.	Declare an array a of size n to store the integers.
4.	Declare a variable sum and initialize it to zero.
5.	Use a for loop to iterate n times:
6.	Use scanf to input each integer and add it to the sum.
7.	Print the final sum using printf.



Program:
```

#include <stdio.h>

int main()
{
    int n, i, sum = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int a[n];

    printf("Enter the elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    printf("Sum = %d", sum);

    return 0;
}
```

Output:
<img width="337" height="207" alt="Screenshot 2026-12-31 083632" src="https://github.com/user-attachments/assets/98f95df9-aac9-440f-8d9e-2e89d9d1c5dd" />



Result:
Thus, the program prints the sum of the integers in the array is verified successfully.


 
EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A      SENTENCE



Aim:

To write a C program that counts the number of words in a given sentence.

Algorithm:

1.	Input the sentence: Take a sentence from the user.
2.	Initialize a counter variable: This will keep track of the number of words.
3.	Process each character of the sentence:
o	Iterate through the sentence, checking each character.
o	If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
4.	Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
5.	Display the result: After processing the sentence, output the total word count.



Program:
```
#include <stdio.h>
#include <string.h>

int main()
{
    char sentence[100];
    int i, count = 0;

    printf("Enter a sentence: ");
    fgets(sentence, sizeof(sentence), stdin);

    for(i = 0; sentence[i] != '\0'; i++)
    {
        if((sentence[i] != ' ' && sentence[i] != '\n') &&
           (i == 0 || sentence[i - 1] == ' '))
        {
            count++;
        }
    }

    printf("Number of words = %d", count);

    return 0;
}
```

Output:
<img width="476" height="96" alt="Screenshot 2026-12-31 083808" src="https://github.com/user-attachments/assets/f723cb8e-51cf-4b10-b022-33fd5159ef77" />



Result:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
