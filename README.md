#include <stdio.h>

int main()
{
    int moisture;

    printf("SMART IRRIGATION CONTROLLER\n");
    printf("---------------------------\n");

    printf("Enter soil moisture level (0-100): ");
    scanf("%d", &moisture);

    if (moisture < 40)
    {
        printf("\nSoil is dry.\n");
        printf("Water Pump: ON\n");
        printf("Irrigation started.\n");
    }
    else
    {
        printf("\nSoil moisture is sufficient.\n");
        printf("Water Pump: OFF\n");
        printf("Irrigation not required.\n");
    }

    return 0;
}
