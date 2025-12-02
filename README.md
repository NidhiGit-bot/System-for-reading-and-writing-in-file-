# System-for-reading-and-writing-in-file-
Basic c-program to create a file and reading and writing a text in it 
#include <stdio.h>

int main() {
    FILE *fp;
    char text[100];

    // Writing to file
    fp = fopen("data.txt", "w");
    if (fp == NULL) {
        printf("Cannot create file!\n");
        return 1;
    }
    fprintf(fp, "Hello, this is a sample text.");
    fclose(fp);

    // Reading from file
    fp = fopen("data.txt", "r");
    if (fp == NULL) {
        printf("Cannot open file to read!\n");
        return 1;
    }
    fgets(text, sizeof(text), fp);
    fclose(fp);

    printf("Text in file: %s\n", text);

    return 0;
}
