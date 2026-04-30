---
modified: 2025-12-10 11:10:00
---
> [!important] C++ equivalent of templates

> For historical and technical reasons beyond  
> our scope, generic array creation is disallowed in Java. Instead, we need to use a cast
```Java
public class FixedCapacityStack<Item>
{
   private Item[] a;   // stack entries
   private int N;      // size
   public FixedCapacityStack(int cap)
   {  a = (Item[]) new Object[cap];  }
   public boolean isEmpty() {  return N == 0; }
   public int size()        {  return N; }
   public void push(Item item)
   {  a[N++] = item; }
   public Item pop()
   {  return a[--N]; }
}
```