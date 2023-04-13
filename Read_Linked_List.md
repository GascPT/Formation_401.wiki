# Linked List


## Introduction
A linked list is a linear data structure that consists of a sequence of elements called nodes. Each node contains a value and a reference or pointer to the next node in the sequence. The first node is called the head, and the last node is called the tail. Linked lists can be singly linked or doubly linked. In a singly linked list, each node only has a pointer to the next node in the sequence. In contrast, a doubly linked list has two pointers in each node, one for the next node and one for the previous node.



## Big O Notation and Linked List

In algorithm analysis, the Big O notation is used to describe the time complexity of an algorithm, or how the runtime of the algorithm scales with the size of the input data. For linked lists, the time complexity of various operations can be expressed using Big O notation as follows:

- Accessing an element: In a linked list, elements are not stored contiguously in memory, so accessing a specific element requires traversing the list from the beginning until the desired element is reached. This means that the time complexity of accessing an element in a linked list is O(n), where n is the number of elements in the list.

- Inserting an element: Inserting an element into a linked list requires creating a new node and updating the pointers of adjacent nodes to link to the new node. The time complexity of inserting an element at the beginning or end of a linked list is O(1), because the operation only involves updating the pointers of a few nodes. However, inserting an element in the middle of the list requires traversing the list to find the insertion point, which takes O(n) time.

- Removing an element: Removing an element from a linked list involves updating the pointers of adjacent nodes to remove the link to the deleted node. Like inserting, removing an element at the beginning or end of a linked list takes O(1) time, while removing an element in the middle takes O(n) time due to the need to traverse the list.

- Searching for an element: Searching for an element in a linked list requires traversing the list and comparing the value of each node to the search key. The time complexity of searching for an element in a linked list is also O(n).

In summary, the time complexity of accessing, inserting, and removing elements in a linked list is O(n), while the time complexity of these operations at the beginning or end of the list is O(1).