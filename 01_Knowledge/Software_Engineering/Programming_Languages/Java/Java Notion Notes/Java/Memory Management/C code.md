---
modified: 2025-12-15 12:42:16
---
# Trie: C
```C
\#include <stdio.h>
\#include <stdlib.h>
\#include <stdbool.h>
\#include <string.h>
\#include <ctype.h>
typedef struct node
{
    bool is_word;
    struct node *children[26];
}
node;
void Addname(node *retrival, char *name);
void Checkname(node *retrival, char *name);
void free_trie(node *current_node);
int main(void)
{
    node *trie = calloc(1, sizeof(node));
    // list of names to add
    char* name_1 = "harry";
    char* name_2 = "hermoine";
    char* name_3 = "ron";
    char* name_4 = "daniel";
    char* name_5 = "danielle";
    // Adding names
    Addname(trie, name_1);
    Addname(trie, name_2);
    Addname(trie, name_3);
    Addname(trie, name_4);
    Addname(trie, name_5);

    Checkname(trie, "hary");
    Checkname(trie, "Harry");
    Checkname(trie, "danielle");
    Checkname(trie, "daniel");
    Checkname(trie, "mike");
    free_trie(trie);
}
void Addname(node *retrival, char *name)
{
    node *pointer = retrival;
    int length = strlen(name);
    // hashing each letter and retriving it in the try
    for (int i = 0; i < length; i++)
    {
        // hasing the letter
        char letter = tolower(name[i]);
        int letter_hash = letter % 26;
        // if last letter, simple change node to true
        if (i == length - 1)
        {
            pointer->is_word = true;
        }
        else
        {
            if (pointer->children[letter_hash] == NULL)
            {
                pointer->children[letter_hash] = calloc(1, sizeof(node));
                if (pointer->children[letter_hash] == NULL)
                {
                    return;
                }
            }
            pointer = pointer->children[letter_hash];
        }
    }
}
void Checkname(node *retrival, char *name)
{
    node *pointer = retrival;
    int length = strlen(name);
    // hashing each letter and retriving it in the try
    for (int i = 0; i < length; i++)
    {
        char letter = tolower(name[i]);
        int letter_hash = letter % 26;
        // if last letter
        if (i == length - 1)
        {
            if (pointer->is_word == true)
            {
                printf("name: %s exists\n", name);
            }
            else
            {
                printf("name: %s doesn't exist\n", name);
            }
        }
        else
        {
            if (pointer->children[letter_hash] == NULL)
            {
                printf("name: %s doesn't exist\n", name);
                return;
            }
            else
            {
                pointer = pointer->children[letter_hash];
            }
        }
    }
}
void free_trie(node *current_node)
{
    for (int i = 0; i < 26; i++)
    {
        if (current_node->children[i]!= NULL)
        {
            free_trie(current_node->children[i]);
        }
    }
    free(current_node);
}
```
## Linked list: C
```C
\#include <stdio.h>
\#include <stdlib.h>
// Prototypes Data types
typedef struct node
{
    int value;
    struct node *next_pointer;
}
node;
typedef struct
{
    node *head;
    int count;
}
LinkedList;
// Prototype Functions
void addNode(LinkedList *list, int number);
void dumpNodes(LinkedList *list);
void freeMemory(node *current_node);
int main(void)
{
    LinkedList  mylist;
    mylist.head = NULL;
    mylist.count = 0;
    addNode(&mylist, 1);
    addNode(&mylist, 2);
    addNode(&mylist, 3);
    addNode(&mylist, 4);
    addNode(&mylist, 5);
    addNode(&mylist, 6);
    dumpNodes(&mylist);
    printf("the current Node head is: %i\n", mylist.head->value);
    freeMemory(mylist.head);
}
void addNode(LinkedList *list, int number)
{
    node *new_node = malloc(sizeof(node)); // create new node
    new_node->value = number; // assign node value
    list->count = list->count +1;
    new_node->next_pointer = list->head;
    list->head = new_node;
}
void dumpNodes(LinkedList *list)
{
    node *tmp_node_pointer = NULL;
    tmp_node_pointer = list->head;
    while (tmp_node_pointer->next_pointer != NULL)
    {
        printf("tmp_node_pointer: %i\n", tmp_node_pointer->value);
        tmp_node_pointer = tmp_node_pointer->next_pointer;
    }
    printf("tmp_node_pointer: %i\n", tmp_node_pointer->value);
}

void freeMemory(node *current_node)
{
    if (current_node->next_pointer != NULL)
    {
        freeMemory(current_node->next_pointer);
    }
    free(current_node);
}
```
## LinkedList: C++
```C
\#include <iostream>
class Node {
    public:
    int value;
    Node *next_node_pointer;
    Node(int value) {
        this->value = value;
        this->next_node_pointer = NULL;
    }
    int getValue() {
        return this->value;
    }

    Node* getNext() {
        return this->next_node_pointer;
    }
};
class LinkedList {
    public:
        Node* head = nullptr;
        int count;
    LinkedList() {
        Node* head = NULL;
        count = 0;
    }

    void addNode(int value) {
        Node* new_node = new Node(value);
        new_node->next_node_pointer = this->head;
        this->head = new_node;
        this->count ++;
    }

    void dumpNode() {
        Node *traverse = NULL;
        traverse = this->head;
        while (traverse != NULL)
        {
            std::cout << traverse->getValue() << std::endl;
            traverse = traverse->getNext();
        }
    }
};
void freeMemory(Node *current_node);

int main(void)
{
    LinkedList mylist = LinkedList();
    mylist.addNode(1);
    mylist.addNode(2);
    mylist.addNode(3);
    mylist.addNode(4);
    mylist.addNode(6);
    mylist.addNode(7);
    mylist.addNode(6);
    // std::cout << mylist.head->getValue() << std::endl;
    mylist.dumpNode();
    freeMemory(mylist.head);
}

void freeMemory(Node *current_node)
{
    if (current_node->getNext() != nullptr)
    {
        freeMemory(current_node->getNext());
    }
    std::cout << "Memory Cleared: " << current_node->getValue() << std::endl;
    delete(current_node);
}
```