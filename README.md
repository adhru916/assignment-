#include <stdio.h>

int main()
{
    int n = 5;

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n - i; j++)
        {
            printf(" ");
        }

        for (int d= 1; d <= (2 * i - 1); d++)
        {
            printf("*");
        }

        printf("\n");
    }

    return 0;
}
