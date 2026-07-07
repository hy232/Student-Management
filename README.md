#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_NAME 50
#define FILE_NAME "students.dat"

struct Student {
    int id;
    char name[MAX_NAME];
    float marks;
    char grade;
};

// ─── Helper Functions ───────────────────────────────────────────

char calculateGrade(float marks) {
    if (marks >= 90) return 'A';
    if (marks >= 80) return 'B';
    if (marks >= 70) return 'C';
    if (marks >= 60) return 'D';
    return 'F';
}

int recordExists(int id) {
    FILE *fp = fopen(FILE_NAME, "rb");
    if (!fp) return 0;
    struct Student s;
    while (fread(&s, sizeof(s), 1, fp))
        if (s.id == id) { fclose(fp); return 1; }
    fclose(fp);
    return 0;
}

// ─── Core Features ──────────────────────────────────────────────

void addStudent() {
    struct Student s;
    printf("\n--- Add Student ---\n");
    printf("Enter ID: ");
    scanf("%d", &s.id);

    if (recordExists(s.id)) {
        printf("Error: Student with ID %d already exists.\n", s.id);
        return;
    }

    printf("Enter Name: ");
    scanf(" %[^\n]", s.name);
    printf("Enter Marks (0-100): ");
    scanf("%f", &s.marks);

    if (s.marks < 0 || s.marks > 100) {
        printf("Error: Marks must be between 0 and 100.\n");
        return;
    }

    s.grade = calculateGrade(s.marks);

    FILE *fp = fopen(FILE_NAME, "ab");
    if (!fp) { printf("Error opening file.\n"); return; }
    fwrite(&s, sizeof(s), 1, fp);
    fclose(fp);

    printf("Student added successfully! Grade: %c\n", s.grade);
}

void displayAll() {
    FILE *fp = fopen(FILE_NAME, "rb");
    if (!fp) { printf("No records found.\n"); return; }

    struct Student s;
    int count = 0;

    printf("\n%-6s %-25s %-8s %-5s\n", "ID", "Name", "Marks", "Grade");
    printf("%-6s %-25s %-8s %-5s\n", "------", "-------------------------", "--------", "-----");

    while (fread(&s, sizeof(s), 1, fp)) {
        printf("%-6d %-25s %-8.2f %-5c\n", s.id, s.name, s.marks, s.grade);
        count++;
    }
    fclose(fp);

    if (count == 0) printf("No records found.\n");
    else printf("\nTotal students: %d\n", count);
}

void searchStudent() {
    int id;
    printf("\n--- Search Student ---\n");
    printf("Enter Student ID to search: ");
    scanf("%d", &id);

    FILE *fp = fopen(FILE_NAME, "rb");
    if (!fp) { printf("No records found.\n"); return; }

    struct Student s;
    int found = 0;

    while (fread(&s, sizeof(s), 1, fp)) {
        if (s.id == id) {
            printf("\nStudent Found:\n");
            printf("  ID    : %d\n", s.id);
            printf("  Name  : %s\n", s.name);
            printf("  Marks : %.2f\n", s.marks);
            printf("  Grade : %c\n", s.grade);
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (!found) printf("Student with ID %d not found.\n", id);
}

void updateStudent() {
    int id;
    printf("\n--- Update Student ---\n");
    printf("Enter Student ID to update: ");
    scanf("%d", &id);

    FILE *fp = fopen(FILE_NAME, "r+b");
    if (!fp) { printf("No records found.\n"); return; }

    struct Student s;
    int found = 0;

    while (fread(&s, sizeof(s), 1, fp)) {
        if (s.id == id) {
            printf("Current Name: %s | Marks: %.2f\n", s.name, s.marks);
            printf("Enter New Name: ");
            scanf(" %[^\n]", s.name);
            printf("Enter New Marks (0-100): ");
            scanf("%f", &s.marks);

            if (s.marks < 0 || s.marks > 100) {
                printf("Error: Invalid marks. Update cancelled.\n");
                fclose(fp);
                return;
            }

            s.grade = calculateGrade(s.marks);

            // Move back one record and overwrite
            fseek(fp, -(long)sizeof(s), SEEK_CUR);
            fwrite(&s, sizeof(s), 1, fp);
            printf("Record updated successfully! New Grade: %c\n", s.grade);
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (!found) printf("Student with ID %d not found.\n", id);
}

void deleteStudent() {
    int id;
    printf("\n--- Delete Student ---\n");
    printf("Enter Student ID to delete: ");
    scanf("%d", &id);

    FILE *fp = fopen(FILE_NAME, "rb");
    FILE *temp = fopen("temp.dat", "wb");
    if (!fp || !temp) { printf("Error opening file.\n"); return; }

    struct Student s;
    int found = 0;

    while (fread(&s, sizeof(s), 1, fp)) {
        if (s.id == id) { found = 1; continue; } // skip deleted record
        fwrite(&s, sizeof(s), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    remove(FILE_NAME);
    rename("temp.dat", FILE_NAME);

    if (found) printf("Student with ID %d deleted successfully.\n", id);
    else printf("Student with ID %d not found.\n", id);
}

// ─── Main Menu ──────────────────────────────────────────────────

int main() {
    int choice;

    printf("===================================\n");
    printf("   Student Management System\n");
    printf("===================================\n");

    do {
        printf("\n--- MENU ---\n");
        printf("1. Add Student\n");
        printf("2. Display All Students\n");
        printf("3. Search Student\n");
        printf("4. Update Student\n");
        printf("5. Delete Student\n");
        printf("0. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addStudent();    break;
            case 2: displayAll();    break;
            case 3: searchStudent(); break;
            case 4: updateStudent(); break;
            case 5: deleteStudent(); break;
            case 0: printf("Goodbye!\n"); break;
            default: printf("Invalid choice. Try again.\n");
        }
    } while (choice != 0);

    return 0;
}