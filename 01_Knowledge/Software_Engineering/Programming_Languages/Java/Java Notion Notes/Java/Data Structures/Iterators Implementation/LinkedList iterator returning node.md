---
modified: 2025-12-15 12:42:15
---
```Java
package Chapter_1_Fundamentals.Chapter1_3.Exercises;
import edu.princeton.cs.algs4.StdOut;
import java.util.Iterator;
public class Exercise1_3_40 {
    public static class MoveToFront<Item> implements Iterable<MoveToFront.Node> {
        Node head;
        int lengthOfLinkedList = 0;
        protected void insert (Item val) {
            // if first node
            Node newNode = new Node(val);
            if (lengthOfLinkedList == 0) {
                head = newNode;
                lengthOfLinkedList++;
                return;
            }
            // Add node to the front of the list
            newNode.next = head;
            head.prev = newNode;
            head = newNode;
            lengthOfLinkedList++;
            // Remove Duplicates from the list
            removeDuplicates(val);
        }
        protected void removeDuplicates(Item val) {
            Node prev = head;
            Node current = head.next;
            while (current != null) {
                if (current.value == val) {
                    prev.next = current.next;
                    current.next.prev = prev.next;
                    current = current.next;
                }
                prev = prev.next;
                current = current.next;
            }
        }
        protected class Node{
            Item value;
            Node next;
            Node prev;
            // Constructors
            Node (Item val, Node nextNode, Node prevNode) {
                value = val; next = nextNode; prev = prevNode;
            }
            Node (Item val) {
                value = val;
            }
        }
        @Override
        public Iterator iterator() {
            return new MoveToFrontIterator();
        }
        private class MoveToFrontIterator implements Iterator{
            Node trav = head;
            MoveToFrontIterator() {}
            public boolean hasNext() {
                return trav != null;
            }
            public Node next() {
                Node item = trav;
                trav = trav.next;
                return item;
            }
            public void remove(){}
        }
    }
    public static void main(String[] args) {
        MoveToFront<Integer> moveToFront = new MoveToFront<>();
        moveToFront.insert(1);
        moveToFront.insert(2);
        moveToFront.insert(3);
        moveToFront.insert(4);
        moveToFront.insert(5);
        moveToFront.insert(6);
        moveToFront.insert(6);
        moveToFront.insert(3);
        for (var item : moveToFront)
            StdOut.println(item.value);
    }
}
```