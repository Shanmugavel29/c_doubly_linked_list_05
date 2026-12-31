# EXPERIMENT 5: DOUBLY LINKED LIST
### NAME: SHANMUGAVEL RM
### REGISTER NO: 212222230142
## AIM
To implement insertion at the end, deletion from the beginning and display operations on a doubly linked list.

## SOFTWARE REQUIRED
- Programming Language: C
- Compiler: GCC
- IDE: Visual Studio Code / Code::Blocks

## PROCEDURE
1. Define a node structure containing data and previous and next pointers.
2. Initialize head to NULL.
3. Allocate memory for a new node using malloc() and read its data.
4. Insert the node at the end of the list and update both links.
5. Delete the first node by updating head, resetting the new head's previous pointer if present, and freeing the removed node.
6. Traverse the list using next pointers to display the elements. Free remaining nodes on exit.

## PROGRAM

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *prev;
    struct node *next;
};

struct node *head = NULL;

void insert(void)
{
    struct node *newnode = malloc(sizeof *newnode);
    struct node *temp;

    if (newnode == NULL) {
        printf("Memory allocation failed.\n");
        return;
    }
    printf("Enter the element: ");
    if (scanf("%d", &newnode->data) != 1) {
        free(newnode);
        return;
    }
    newnode->prev = NULL;
    newnode->next = NULL;
    if (head == NULL) {
        head = newnode;
    } else {
        temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newnode;
        newnode->prev = temp;
    }
    printf("Node inserted successfully.\n");
}

void delete_node(void)
{
    struct node *temp;
    if (head == NULL) {
        printf("List is empty.\n");
        return;
    }
    temp = head;
    head = head->next;
    if (head != NULL)
        head->prev = NULL;
    printf("Deleted element: %d\n", temp->data);
    free(temp);
}

void display(void)
{
    struct node *temp = head;
    if (head == NULL) {
        printf("List is empty.\n");
        return;
    }
    printf("Doubly Linked List: ");
    while (temp != NULL) {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

void free_list(void)
{
    while (head != NULL) {
        struct node *temp = head;
        head = head->next;
        free(temp);
    }
}

int main(void)
{
    int choice;
    while (1) {
        printf("\n1. INSERT\n2. DELETE\n3. DISPLAY\n4. EXIT\n");
        printf("Enter your choice: ");
        if (scanf("%d", &choice) != 1) {
            free_list();
            return 1;
        }
        switch (choice) {
            case 1: insert(); break;
            case 2: delete_node(); break;
            case 3: display(); break;
            case 4: free_list(); return 0;
            default: printf("Invalid choice!\n");
        }
    }
}
```

## OUTPUT
<img width="840" height="1430" alt="exp5-output" src="https://github.com/user-attachments/assets/b17dc251-b36c-442b-9061-30dffdc03113" />


## RESULT
Thus, the C program for doubly linked list was successfully compiled and executed.
