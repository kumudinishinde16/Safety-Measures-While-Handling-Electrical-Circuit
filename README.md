# Safety-Measures-While-Handling-Electrical-Circuit
#include <stdio.h>

int main() {
    int switchStatus;
    float voltage, current;

    printf("Switch ON(1) or OFF(0): ");
    scanf("%d", &switchStatus);

    if (switchStatus == 1) {
        printf("Voltage: ");
        scanf("%f", &voltage);
        printf("Current: ");
        scanf("%f", &current);

        if (voltage <= 240 && current <= 10) {
            printf("Circuit is ON and safe.\n");
        } else {
            printf("Unsafe! Circuit turning OFF.\n");
        }
    } else if (switchStatus == 0) {
        printf("Circuit is OFF.\n");
    } else {
        printf("Invalid input!\n");
    }

    return 0;
}


