# C-programming-
My C programming experiments and learning.

#include <stdio.h>

int main()
{
    int answer, score = 0;

    printf("====================================\n");
    printf("       C PROGRAMMING QUIZ\n");
    printf("====================================\n");

    // Question 1
    printf("\n1. Who developed C language?\n");
    printf("1. James Gosling\n");
    printf("2. Dennis Ritchie\n");
    printf("3. Bjarne Stroustrup\n");
    printf("4. Guido van Rossum\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 2)
        score++;

    // Question 2
    printf("\n2. Which symbol ends a C statement?\n");
    printf("1. .\n2. ;\n3. :\n4. ,\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 2)
        score++;

    // Question 3
    printf("\n3. Which function is used to display output?\n");
    printf("1. scanf()\n2. main()\n3. printf()\n4. gets()\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 3)
        score++;

    // Question 4
    printf("\n4. Which data type stores integers?\n");
    printf("1. float\n2. char\n3. int\n4. double\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 3)
        score++;

    // Question 5
    printf("\n5. Which operator is used for multiplication?\n");
    printf("1. +\n2. *\n3. /\n4. %%\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 2)
        score++;

    // Question 6
    printf("\n6. Which header file is used for printf()?\n");
    printf("1. stdio.h\n2. math.h\n3. string.h\n4. conio.h\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 1)
        score++;

    // Question 7
    printf("\n7. What is the index of the first array element?\n");
    printf("1. 1\n2. -1\n3. 0\n4. 2\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 3)
        score++;

    // Question 8
    printf("\n8. Which loop executes at least once?\n");
    printf("1. for\n2. while\n3. do-while\n4. None\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 3)
        score++;

    // Question 9
    printf("\n9. Which keyword returns a value from a function?\n");
    printf("1. break\n2. return\n3. continue\n4. switch\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 2)
        score++;

    // Question 10
    printf("\n10. Which operator checks equality?\n");
    printf("1. =\n2. !=\n3. ==\n4. >=\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if(answer == 3)
        score++;

    // Final Result
    printf("\n====================================\n");
    printf("           QUIZ RESULT\n");
    printf("====================================\n");

    printf("Total Questions : 10\n");
    printf("Correct Answers : %d\n", score);
    printf("Wrong Answers   : %d\n", 10 - score);
    printf("Final Score     : %d/10\n", score);

    if(score >= 8)
        printf("Performance: Excellent!\n");
    else if(score >= 5)
        printf("Performance: Good!\n");
    else
        printf("Performance: Keep Practicing!\n");

    printf("====================================\n");

    return 0;
}
