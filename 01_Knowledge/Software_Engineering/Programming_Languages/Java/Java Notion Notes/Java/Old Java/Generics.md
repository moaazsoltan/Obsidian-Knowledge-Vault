---
modified: 2025-12-15 12:42:05
---
> a generic in java is basically a place holder for a data type, right?
# Generic Stack
```Java
package TestingGenerics;
public class Stack<Item> {
    private Node first = null;
    private class Node
    {
        Item item;
        Node next;
    }
    public boolean isEmpty()
    {
        return first == null;
    }
    public void push(Item item)
    {
        Node oldfirst = first;
        first = new Node();
        first.item = item;
        first.next = oldfirst;
    }
    public Item pop()
    {
        Item item = first.item;
        first = first.next;
        return item;
    }
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```
# Generic Arrays (Must include cast
```Java
public class FixedCapacityStack <Item> 
{
    private Item[] s;
    private int N = 0;
    public FixedCapacityStack(int capacity)
    { s  = (Item[]) new Object[capacity];}
    public boolean isEmpty()
    { return N == 0; }
    public void push (Item item)
    { s[N++] = item; }
    public Item pop ()
    { return s[--N]; }
    public static void main(String[] args)
    {
        System.out.println("test");
    }
}
```