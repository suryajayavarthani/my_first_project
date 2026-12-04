#include <stdio.h>
#include <string.h>

#define MAX_TASKS 10
#define MAX_LENGTH 100

// Structure to hold task details
struct Task {
    char description[MAX_LENGTH];
    int completed; // 0 = pending, 1 = done
};

// Function prototypes
void addTask(struct Task tasks[], int *count);
void viewTasks(struct Task tasks[], int count);
void completeTask(struct Task tasks[], int count);

int main() {
    struct Task tasks[MAX_TASKS];
    int taskCount = 0;
    int choice;

    while (1) {
        printf("\n--- Simple C Task Manager ---\n");
        printf("1. Add Task\n");
        printf("2. View Tasks\n");
        printf("3. Mark Task as Completed\n");
        printf("4. Exit\n");
        printf("Choose an option: ");
        
        if (scanf("%d", &choice) != 1) {
            // Clear invalid input
            while (getchar() != '\n');
            printf("Invalid input. Please enter a number.\n");
            continue;
        }
        getchar(); // Consume trailing newline character

        switch (choice) {
            case 1:
                addTask(tasks, &taskCount);
                break;
            case 2:
                viewTasks(tasks, taskCount);
                break;
            case 3:
                completeTask(tasks, taskCount);
                break;
            case 4:
                printf("Exiting program. Goodbye!\n");
                return 0;
            default:
                printf("Invalid option. Try again.\n");
        }
    }
    return 0;
}

void addTask(struct Task tasks[], int *count) {
    if (*count >= MAX_TASKS) {
        printf("Task list is full!\n");
        return;
    }

    printf("Enter task description: ");
    fgets(tasks[*count].description, MAX_LENGTH, stdin);
    
    // Remove trailing newline added by fgets
    tasks[*count].description[strcspn(tasks[*count].description, "\n")] = '\0';
    tasks[*count].completed = 0;
    
    (*count)++;
    printf("Task added successfully!\n");
}

void viewTasks(struct Task tasks[], int count) {
    if (count == 0) {
        printf("No tasks available.\n");
        return;
    }

    printf("\nYour Tasks:\n");
    for (int i = 0; i < count; i++) {
        printf("%d. [%c] %s\n", 
               i + 1, 
               tasks[i].completed ? 'X' : ' ', 
               tasks[i].description);
    }
}

void completeTask(struct Task tasks[], int count) {
    if (count == 0) {
        printf("No tasks to complete.\n");
        return;
    }

    int taskNum;
    viewTasks(tasks, count);
    printf("Enter task number to mark complete: ");
    scanf("%d", &taskNum);

    if (taskNum < 1 || taskNum > count) {
        printf("Invalid task number.\n");
    } else {
        tasks[taskNum - 1].completed = 1;
        printf("Task %d marked as completed!\n", taskNum);
    }
}


