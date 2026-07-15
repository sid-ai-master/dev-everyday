# LeetCode Linked List Problems - Solutions

## 206. Reverse Linked List

### Problem Description
Reverse a singly linked list.

### Test Case
Input: 1->2->3->4->5->NULL
Output: 5->4->3->2->1->NULL

### Java Code
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        
        while (curr != null) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        return prev;
    }
}
```

---

## 21. Merge Two Sorted Lists

### Problem Description
Merge two sorted linked lists and return it as a new list. The new list should be made by splicing together the nodes of the two lists.

### Test Case
Input: l1 = 1->2->4, l2 = 1->3->4
Output: 1->1->2->3->4->4

### Java Code
```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(0);
        ListNode current = dummy;
        
        while (list1 != null && list2 != null) {
            if (list1.val <= list2.val) {
                current.next = list1;
                list1 = list1.next;
            } else {
                current.next = list2;
                list2 = list2.next;
            }
            current = current.next;
        }
        
        if (list1 != null) {
            current.next = list1;
        } else {
            current.next = list2;
        }
        
        return dummy.next;
    }
}
```

---

## 203. Remove Linked List Elements

### Problem Description
Remove all elements from a linked list of integers that have value val.

### Test Case
Input: head = [1,2,6,3,4,5,6], val = 6
Output: [1,2,3,4,5]

### Java Code
```java
class Solution {
    public ListNode removeElements(ListNode head, int val) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode current = dummy;
        
        while (current.next != null) {
            if (current.next.val == val) {
                current.next = current.next.next;
            } else {
                current = current.next;
            }
        }
        
        return dummy.next;
    }
}
```

---

## 876. Middle of the Linked List

### Problem Description
Given a non-empty, singly linked list with head node head, return a middle node of linked list. If there are two middle nodes, return the second one.

### Test Case
Input: head = [1,2,3,4,5]
Output: [3,4,5]

### Java Code
```java
class Solution {
    public ListNode middleNode(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        return slow;
    }
}
```

---

## 141. Linked List Cycle

### Problem Description
Given head, the head of a linked list, determine if the linked list has a cycle in it. Return true if there is a cycle in the linked list. Otherwise, return false.

### Test Case
Input: head = [3,2,0,-4], pos = 1 (cycle at position 1)
Output: true

### Java Code
```java
class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) {
                return true;
            }
        }
        
        return false;
    }
}
```

---

## 142. Linked List Cycle II

### Problem Description
Given a linked list, return the node where the cycle begins. If there is no cycle, return null.

### Test Case
Input: head = [3,2,0,-4], pos = 1
Output: tail connects to node index 1

### Java Code
```java
class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) {
                ListNode node1 = head;
                ListNode node2 = slow;
                while (node1 != node2) {
                    node1 = node1.next;
                    node2 = node2.next;
                }
                return node1;
            }
        }
        
        return null;
    }
}
```

---

## 19. Remove Nth Node From End of List

### Problem Description
Given the head of a linked list, remove the nth node from the end of the list and return its head.

### Test Case
Input: head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]

### Java Code
```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode first = dummy;
        ListNode second = dummy;
        
        for (int i = 0; i <= n; i++) {
            first = first.next;
        }
        
        while (first != null) {
            first = first.next;
            second = second.next;
        }
        
        second.next = second.next.next;
        
        return dummy.next;
    }
}
```

---

## 160. Intersection of Two Linked Lists

### Problem Description
Given the heads of two singly linked-lists headA and headB, return the node at which the two lists intersect. If the two linked lists have no intersection at all, return null.

### Test Case
Input: intersectVal = 8, listA = [4,1,8,4,5], listB = [5,6,1,8,4,5], skipA = 2, skipB = 3
Output: Intersected at '8'

### Java Code
```java
class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode a = headA;
        ListNode b = headB;
        
        while (a != b) {
            a = (a == null) ? headB : a.next;
            b = (b == null) ? headA : b.next;
        }
        
        return a;
    }
}
```

---

## 234. Palindrome Linked List

### Problem Description
Given the head of a singly linked list, return true if it is a palindrome.

### Test Case
Input: head = [1,2,2,1]
Output: true

### Java Code
```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        if (head == null || head.next == null) {
            return true;
        }
        
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        ListNode prev = null;
        ListNode curr = slow;
        while (curr != null) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        ListNode left = head;
        ListNode right = prev;
        while (right != null) {
            if (left.val != right.val) {
                return false;
            }
            left = left.next;
            right = right.next;
        }
        
        return true;
    }
}
```

---

## 92. Reverse Linked List II

### Problem Description
Given the head of a singly linked list and two integers left and right where left <= right, reverse the nodes of the list from position left to position right, and return the reversed list.

### Test Case
Input: head = [1,2,3,4,5], left = 2, right = 4
Output: [1,4,3,2,5]

### Java Code
```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        if (head == null || head.next == null) {
            return head;
        }
        
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode prevLeft = dummy;
        
        for (int i = 0; i < left - 1; i++) {
            prevLeft = prevLeft.next;
        }
        
        ListNode curr = prevLeft.next;
        ListNode prev = prevLeft;
        
        for (int i = 0; i < right - left + 1; i++) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        prevLeft.next.next = curr;
        prevLeft.next = prev;
        
        return dummy.next;
    }
}
```

---

## 24. Swap Nodes in Pairs

### Problem Description
Given a linked list, swap every two adjacent nodes and return its head. You must solve the problem without modifying the values in the list's nodes (i.e., only nodes themselves may be changed).

### Test Case
Input: head = [1,2,3,4]
Output: [2,1,4,3]

### Java Code
```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode current = dummy;
        
        while (current.next != null && current.next.next != null) {
            ListNode first = current.next;
            ListNode second = current.next.next;
            
            first.next = second.next;
            second.next = first;
            current.next = second;
            
            current = first;
        }
        
        return dummy.next;
    }
}
```

---

## 25. Reverse Nodes in k-Group

### Problem Description
Given the head of a linked list, reverse the nodes of the list k at a time, and return the modified list. k is a positive integer and is less than or equal to the length of the linked list. If the number of nodes is not a multiple of k then left-out nodes, in the end, should remain as is.

### Test Case
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]

### Java Code
```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode prevGroup = dummy;
        
        while (true) {
            ListNode kthNode = prevGroup;
            for (int i = 0; i < k; i++) {
                kthNode = kthNode.next;
                if (kthNode == null) {
                    return dummy.next;
                }
            }
            
            ListNode nextGroup = kthNode.next;
            ListNode[] reversed = reverseGroup(prevGroup.next, kthNode);
            prevGroup.next = reversed[0];
            reversed[1].next = nextGroup;
            prevGroup = reversed[1];
        }
    }
    
    private ListNode[] reverseGroup(ListNode head, ListNode tail) {
        ListNode prev = tail.next;
        ListNode curr = head;
        
        while (prev != tail) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        return new ListNode[]{tail, head};
    }
}
```

---

## 143. Reorder List

### Problem Description
You are given the head of a singly linked list with values [a1, a2, ..., an]. Reorder the list to be [a1, an, a2, an-1, a3, an-2, ...].

### Test Case
Input: head = [1,2,3,4]
Output: [1,4,2,3]

### Java Code
```java
class Solution {
    public void reorderList(ListNode head) {
        if (head == null || head.next == null) {
            return;
        }
        
        // Find middle
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // Reverse second half
        ListNode prev = null;
        ListNode curr = slow;
        while (curr != null) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        // Merge
        ListNode first = head;
        ListNode second = prev;
        while (first != null && second != null) {
            ListNode tempFirst = first.next;
            ListNode tempSecond = second.next;
            
            first.next = second;
            second.next = tempFirst;
            
            first = tempFirst;
            second = tempSecond;
        }
    }
}
```

---

## 86. Partition List

### Problem Description
Given the head of a linked list and a value x, partition the linked list such that all nodes less than x come before nodes greater than or equal to x.

### Test Case
Input: head = [1,4,3,2,5,2], x = 3
Output: [1,2,2,4,3,5]

### Java Code
```java
class Solution {
    public ListNode partition(ListNode head, int x) {
        ListNode dummy1 = new ListNode(0);
        ListNode dummy2 = new ListNode(0);
        ListNode curr1 = dummy1;
        ListNode curr2 = dummy2;
        
        while (head != null) {
            if (head.val < x) {
                curr1.next = head;
                curr1 = curr1.next;
            } else {
                curr2.next = head;
                curr2 = curr2.next;
            }
            head = head.next;
        }
        
        curr2.next = null;
        curr1.next = dummy2.next;
        
        return dummy1.next;
    }
}
```

---

## 328. Odd Even Linked List

### Problem Description
Given the head of a singly linked list, group all nodes with odd indices together followed by the nodes with even indices, and return the new head.

### Test Case
Input: head = [1,2,3,4,5]
Output: [1,3,5,2,4]

### Java Code
```java
class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        
        ListNode odd = head;
        ListNode even = head.next;
        ListNode evenHead = even;
        
        while (even != null && even.next != null) {
            odd.next = even.next;
            odd = odd.next;
            even.next = odd.next;
            even = even.next;
        }
        
        odd.next = evenHead;
        
        return head;
    }
}
```

---

## 61. Rotate List

### Problem Description
Given the head of a linked list, rotate the list to the right by k places.

### Test Case
Input: head = [1,2,3,4,5], k = 2
Output: [4,5,1,2,3]

### Java Code
```java
class Solution {
    public ListNode rotateRight(ListNode head, int k) {
        if (head == null || head.next == null || k == 0) {
            return head;
        }
        
        // Find length and last node
        ListNode curr = head;
        int length = 1;
        while (curr.next != null) {
            curr = curr.next;
            length++;
        }
        
        // Adjust k
        k = k % length;
        if (k == 0) {
            return head;
        }
        
        // Connect last to head to form circle
        curr.next = head;
        
        // Move to (length - k)th node
        curr = head;
        for (int i = 0; i < length - k; i++) {
            curr = curr.next;
        }
        
        // New head is next node
        ListNode newHead = curr.next;
        curr.next = null;
        
        return newHead;
    }
}
```

---

## 23. Merge k Sorted Lists

### Problem Description
You are given an array of k linked-lists lists, each linked-list is sorted in ascending order. Merge all the linked-lists into one sorted linked-list and return it.

### Test Case
Input: lists = [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]

### Java Code
```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) {
            return null;
        }
        
        PriorityQueue<ListNode> minHeap = new PriorityQueue<>((a, b) -> a.val - b.val);
        
        for (ListNode list : lists) {
            if (list != null) {
                minHeap.add(list);
            }
        }
        
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (!minHeap.isEmpty()) {
            ListNode minNode = minHeap.poll();
            curr.next = minNode;
            curr = curr.next;
            
            if (minNode.next != null) {
                minHeap.add(minNode.next);
            }
        }
        
        return dummy.next;
    }
}
```

---

## 148. Sort List

### Problem Description
Given the head of a linked list, sort the list in ascending order and return the sorted list head.

### Test Case
Input: head = [4,2,1,3]
Output: [1,2,3,4]

### Java Code
```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        
        // Find middle
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        while (fast != null && fast.next != null) {
            prev = slow;
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // Split into two halves
        prev.next = null;
        
        // Recursively sort both halves
        ListNode left = sortList(head);
        ListNode right = sortList(slow);
        
        // Merge sorted halves
        return merge(left, right);
    }
    
    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }
        
        curr.next = (l1 != null) ? l1 : l2;
        
        return dummy.next;
    }
}
```

---

## 138. Copy List with Random Pointer

### Problem Description
A linked list of length n is given such that each node contains an additional random pointer, which could point to any node in the list, or null. Construct a deep copy of the list.

### Test Case
Input: head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]

### Java Code
```java
class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) {
            return null;
        }
        
        Map<Node, Node> map = new HashMap<>();
        Node curr = head;
        
        // First pass: create copy nodes
        while (curr != null) {
            map.put(curr, new Node(curr.val));
            curr = curr.next;
        }
        
        curr = head;
        // Second pass: connect nodes and random pointers
        while (curr != null) {
            map.get(curr).next = map.get(curr.next);
            map.get(curr).random = map.get(curr.random);
            curr = curr.next;
        }
        
        return map.get(head);
    }
}
```

---

## 146. LRU Cache

### Problem Description
Design a data structure that follows the constraints of a Least Recently Used (LRU) cache. Implement the LRUCache class with get(key) and put(key, value) operations.

### Test Case
Input: LRUCache(2), put(1, 1), put(2, 2), get(1), put(3, 3), get(2), put(4, 4), get(1), get(3), get(4)
Output: [null, null, null, 1, null, -1, null, -1, 3, 4]

### Java Code
```java
class LRUCache {
    class Node {
        int key, value;
        Node prev, next;
        
        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }
    
    private int capacity;
    private Map<Integer, Node> map = new HashMap<>();
    private Node head = new Node(0, 0);
    private Node tail = new Node(0, 0);
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        if (!map.containsKey(key)) {
            return -1;
        }
        
        Node node = map.get(key);
        remove(node);
        insert(node);
        
        return node.value;
    }
    
    public void put(int key, int value) {
        if (map.containsKey(key)) {
            Node node = map.get(key);
            remove(node);
            node.value = value;
            insert(node);
        } else {
            if (map.size() == capacity) {
                Node nodeToRemove = tail.prev;
                remove(nodeToRemove);
                map.remove(nodeToRemove.key);
            }
            
            Node newNode = new Node(key, value);
            insert(newNode);
            map.put(key, newNode);
        }
    }
    
    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void insert(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

---

## 707. Design Linked List

### Problem Description
Design your implementation of the linked list. You can choose to use a singly or doubly linked list. A node in a singly linked list should have two attributes: val and next. A node in a doubly linked list should have three attributes: val, next and prev.

### Test Case
Input: ["MyLinkedList","addAtHead","addAtTail","addAtIndex","get","deleteAtIndex"]
       [[],[1],[3],[1,2],[1],[1]]
Output: [null,null,null,null,2,null]

### Java Code
```java
class MyLinkedList {
    class Node {
        int val;
        Node next;
        
        Node(int val) {
            this.val = val;
        }
    }
    
    private Node head;
    private int size;
    
    public MyLinkedList() {
        head = null;
        size = 0;
    }
    
    public int get(int index) {
        if (index < 0 || index >= size) {
            return -1;
        }
        
        Node curr = head;
        for (int i = 0; i < index; i++) {
            curr = curr.next;
        }
        
        return curr.val;
    }
    
    public void addAtHead(int val) {
        Node newNode = new Node(val);
        newNode.next = head;
        head = newNode;
        size++;
    }
    
    public void addAtTail(int val) {
        Node newNode = new Node(val);
        
        if (head == null) {
            head = newNode;
        } else {
            Node curr = head;
            while (curr.next != null) {
                curr = curr.next;
            }
            curr.next = newNode;
        }
        
        size++;
    }
    
    public void addAtIndex(int index, int val) {
        if (index < 0 || index > size) {
            return;
        }
        
        if (index == 0) {
            addAtHead(val);
            return;
        }
        
        Node newNode = new Node(val);
        Node curr = head;
        for (int i = 0; i < index - 1; i++) {
            curr = curr.next;
        }
        
        newNode.next = curr.next;
        curr.next = newNode;
        size++;
    }
    
    public void deleteAtIndex(int index) {
        if (index < 0 || index >= size) {
            return;
        }
        
        if (index == 0) {
            head = head.next;
        } else {
            Node curr = head;
            for (int i = 0; i < index - 1; i++) {
                curr = curr.next;
            }
            curr.next = curr.next.next;
        }
        
        size--;
    }
}
```

---

## 430. Flatten a Multilevel Doubly Linked List

### Problem Description
You are given a doubly linked list with an additional child pointer. Flatten the list so that all the nodes appear in a single-level doubly linked list with the order the same as the depth-first traversal.

### Test Case
Input: head = [1,2,3,4,5,6,null,null,null,7,8,9,10,null,null,11,12]
Output: [1,2,3,7,8,11,12,9,10,4,5,6]

### Java Code
```java
class Solution {
    public Node flatten(Node head) {
        if (head == null) {
            return head;
        }
        
        flatten(head, null);
        
        return head;
    }
    
    private Node flatten(Node head, Node next) {
        if (head == null) {
            return next;
        }
        
        if (head.child == null) {
            head.next = flatten(head.next, next);
            if (head.next != null) {
                head.next.prev = head;
            }
            return head;
        }
        
        Node child = head.child;
        head.child = null;
        
        Node tail = flatten(child, flatten(head.next, next));
        head.next = tail;
        if (tail != null) {
            tail.prev = head;
        }
        
        return head;
    }
}
```

---

## 1721. Swapping Nodes in a Linked List

### Problem Description
You are given the head of a linked list, and an integer k. Return the head of the linked list after swapping the values of the kth node from the beginning and the kth node from the end of the list.

### Test Case
Input: head = [1,2,3,4,5], k = 2
Output: [1,4,3,2,5]

Explanation: The node at position 2 from the beginning has value 2, and the node at position 2 from the end has value 4. After swapping their values, the list becomes [1,4,3,2,5].

### Java Code
```java
class Solution {
    public ListNode swapNodes(ListNode head, int k) {
        ListNode curr = head;
        int length = 0;
        
        // Find the length of the linked list
        while (curr != null) {
            length++;
            curr = curr.next;
        }
        
        // Find the kth node from the beginning
        curr = head;
        for (int i = 1; i < k; i++) {
            curr = curr.next;
        }
        ListNode first = curr;
        
        // Find the kth node from the end (which is (length - k + 1)th node from the beginning)
        curr = head;
        for (int i = 1; i < length - k + 1; i++) {
            curr = curr.next;
        }
        ListNode second = curr;
        
        // Swap the values
        int temp = first.val;
        first.val = second.val;
        second.val = temp;
        
        return head;
    }
}
```

---

## ListNode Definition
Use this definition for all problems:

```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}
```

## Node Definition (for problems with additional pointers)

```java
class Node {
    int val;
    List<Node> children;
    
    Node() {}
    Node(int val) { this.val = val; }
    Node(int val, List<Node> children) { this.val = val; this.children = children; }
}
```

## Node Definition (for problem 138 - Copy List with Random Pointer)

```java
class Node {
    int val;
    Node next;
    Node random;
    
    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
```

## Node Definition (for problem 430 - Flatten Multilevel Doubly Linked List)

```java
class Node {
    public int val;
    public Node prev;
    public Node next;
    public Node child;
    
    public Node(int val) {
        this.val = val;
    }
}
```

