---
modified: 2026-02-04 17:25:12
---
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Data Structures/Iterators Implementation/LinkedList iterator returning node]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Data Structures/Iterators Implementation/Random Iterator for Array]]

> Book Quote
> 
> to implement iteration in a collection, the ﬁrst step is to include
> 
> **import java.util.Iterator;**  
> so that our code can refer to Java’s Iterator interface. The second step is to add
> 
> ```Java
> implements  Iterable<Item>
> ```
> 
> to the class declaration, a promise to provide an iterator() method. The iterator()  
> method itself simply returns an object from a class that implements the Iterator  
> interface:
> 
> ```Java
> public Iterator<Item> iterator()
> {  return new ListIterator();  }
> ```
> 
> > [!important] This code is a promise to implement a class that implements the hasNext(), next(),
> > 
> >   
> > and remove() methods that are called when a client uses the foreach construct. To  
> > implement these methods, the nested class ListIterator in Algorithm 1.4 maintains  
> > an instance variable current that keeps track of the current node on the list. Then the  
> > hasNext() method tests if current is null, and the next() method saves a reference  
> > to the current item, updates current to refer to the next node on the list, and returns  
> > the saved reference.

> [!important] Technically, to conform to the Iterator speciﬁcation, we should throw exceptions in two cases: an UnsupportedOperationException if a client calls remove() and a NoSuchElementException if a client calls next() when i is 0.
```Java
public Iterator<Item> iterator()
   {  return new ListIterator();  }
   private class ListIterator implements Iterator<Item>
   {
       private Node current = first;
       public boolean hasNext()
       {  return current != null;  }
       public void remove() { }
       public Item next()
       {
           Item item = current.item;
           current = current.next;
           return item;
       }
   }
```
```Java
public Iterator<Item> iterator()
{  return new ReverseArrayIterator();  }
```
```Java
public interface    Iterator<Item>
{
    boolean hasNext();
    Item next();
    void remove();
}
```
```Java
private class ReverseArrayIterator implements Iterator<Item>
{
   private int i = N;
   public boolean hasNext() {  return i > 0;   }
   public Item next()       {  return a[--i];  }
   public void remove()     {                  }
}
```