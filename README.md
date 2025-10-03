# USE-OF-BINARY-SYSTEM-IN-TRAFFIC-LIGHT-SYSTEM
#include <stdio.h>

int main() {
    int red, green, yellow;

    // Input the status of each light (1 for ON, 0 for OFF)
    printf("Enter red light status (1=ON, 0=OFF): ");
    scanf("%d", &red);

    printf("Enter green light status (1=ON, 0=OFF): ");
    scanf("%d", &green);

    printf("Enter yellow light status (1=ON, 0=OFF): ");
    scanf("%d", &yellow);

    // Check and print status of red light
    if(red == 1) {
        printf("Red light is ON.\n");
    } else {
        printf("Red light is OFF.\n");
    }

    // Check and print status of green light
    if(green == 1) {
        printf("Green light is ON.\n");
    } else {
        printf("Green light is OFF.\n");
    }

    // Check and print status of yellow light
    if(yellow == 1) {
        printf("Yellow light is ON.\n");
    } else {
        printf("Yellow light is OFF.\n");
    }

