# Computer-Graphics
experiment 1-DDA line drawing
'''
#include <stdio.h>
#include <graphics.h>
#include <math.h>

void ddaline(int x0, int y0, int x1, int y1) {
    int dx = x1 - x0;
    int dy = y1 - y0;
    int steps = abs(dx) >= abs(dy) ? abs(dx) : abs(dy);

    float xIncrement = (float) dx / steps;
    float yIncrement = (float) dy / steps;

    float x = x0;
    float y = y0;

    for (int i = 0; i <= steps; i++) {
        putpixel(round(x), round(y), WHITE);
        x += xIncrement;
        y += yIncrement;
    }
}

int main() {
    int gd = DETECT, gm;
    int x0, y0, x1, y1;
    initgraph(&gd, &gm, "C:\\TCS\\BGI");

    printf("Enter starting coordinates (x0, y0): ");
    scanf("%d %d", &x0, &y0);
    printf("Enter ending coordinates (x1, y1): ");
    scanf("%d %d", &x1, &y1);

    ddaline(x0, y0, x1, y1);

    getch();
    closegraph();
    return 0;
}
'''

experiment 2 - Midpoint circle drawing algorithm

#include <iostream>
#include <graphics.h>

void drawCircle(int xc, int yc, int x, int y) {
    putpixel(xc + x, yc + y, WHITE);
    putpixel(xc - x, yc + y, WHITE);
    putpixel(xc + x, yc - y, WHITE);
    putpixel(xc - x, yc - y, WHITE);
    putpixel(xc + y, yc + x, WHITE);
    putpixel(xc - y, yc + x, WHITE);
    putpixel(xc + y, yc - x, WHITE);
    putpixel(xc - y, yc - x, WHITE);
}

void midpointCircle(int xc, int yc, int r) {
    int x = 0, y = r;
    int d = 3 - 2 * r;

    while (x <= y) {
        drawCircle(xc, yc, x, y);
        if (d < 0) {
            d += 4 * x + 6;
        } else {
            d += 4 * (x - y) + 10;
            y--;
        }
        x++;
        delay(50);
        drawCircle(xc, yc, x, y);
    }
}

int main() {
    int gd = DETECT, gm;
    initgraph(&gd, &gm, "");

    int xc = 320, yc = 240, r = 100;
    midpointCircle(xc, yc, r);

    getch();
    closegraph();
    return 0;
}

experiment 3 - bressenham line drawing algorithm
#include <graphics.h>
#include <conio.h>
#include <stdio.h>
#include <stdlib.h>

void bresenham(int x1, int y1, int x2, int y2) {
    int dx = abs(x2 - x1);
    int dy = abs(y2 - y1);
    int p = 2 * dy - dx;
    int x, y, xEnd;

    if (x1 > x2) {
        x = x2;
        y = y2;
        xEnd = x1;
    } else {
        x = x1;
        y = y1;
        xEnd = x2;
    }

    putpixel(x, y, WHITE);

    while (x < xEnd) {
        x++;
        if (p < 0) {
            p += 2 * dy;
        } else {
            y++;
            p += 2 * (dy - dx);
        }
        putpixel(x, y, WHITE);
    }
}

int main() {
    int gd = DETECT, gm;
    int x1, y1, x2, y2;

    printf("Enter x1 and y1: ");
    scanf("%d %d", &x1, &y1);
    printf("Enter x2 and y2: ");
    scanf("%d %d", &x2, &y2);

    initgraph(&gd, &gm, "C:\\TurboC3\\BGI");
    bresenham(x1, y1, x2, y2);

    getch();
    closegraph();
    return 0;
}

  experiment 4 - boundary fill algo(4 connected)
  #include <graphics.h>
#include <conio.h>

int getPixelColor(int x, int y) {
    return getpixel(x, y);
}

void setPixelColor(int x, int y, int fill_color) {
    putpixel(x, y, fill_color);
}

void boundaryFill(int x, int y, int fill_color, int boundary_color) {
    int current = getPixelColor(x, y);
    if (current != boundary_color && current != fill_color) {
        setPixelColor(x, y, fill_color);
        boundaryFill(x + 1, y, fill_color, boundary_color);
        boundaryFill(x - 1, y, fill_color, boundary_color);
        boundaryFill(x, y + 1, fill_color, boundary_color);
        boundaryFill(x, y - 1, fill_color, boundary_color);
    }
}

int main() {
    int gd = DETECT, gm;
    initgraph(&gd, &gm, "");

    rectangle(100, 100, 200, 200);
    boundaryFill(150, 150, 1, 15);

    getch();
    closegraph();
    return 0;
}

experiment 5 - Flood fill algo
#include <graphics.h>
#include <conio.h>

int getPixelColor(int x, int y) {
    return getpixel(x, y);
}

void setPixelColor(int x, int y, int fill_color) {
    putpixel(x, y, fill_color);
}

void floodFill(int x, int y, int old_color, int new_color) {
    int current = getPixelColor(x, y);
    if (current == old_color && current != new_color) {
        setPixelColor(x, y, new_color);
        floodFill(x + 1, y, old_color, new_color);
        floodFill(x - 1, y, old_color, new_color);
        floodFill(x, y + 1, old_color, new_color);
        floodFill(x, y - 1, old_color, new_color);
    }
}

int main() {
    int gd = DETECT, gm;
    initgraph(&gd, &gm, "");

    rectangle(100, 100, 200, 200);
    int old_color = getPixelColor(150, 150);
    int new_color = RED;

    floodFill(150, 150, old_color, new_color);

    getch();
    closegraph();
    return 0;
}
