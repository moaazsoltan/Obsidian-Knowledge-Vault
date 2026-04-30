---
modified: 2026-02-17 11:16:02
---
```Java
package Chapter1_3.Exercises;
import edu.princeton.cs.algs4.StdOut;
import edu.princeton.cs.algs4.StdRandom;
import java.util.Iterator;
@SuppressWarnings("unchecked")
public class Exercise1_3_35 {
    public static class RandomQueue<Item> implements Iterable<Item> {
        int numberOfElements = 0;
        int ArrSize = 4;
        Item[] Arr = (Item[]) new Object[ArrSize];
        public boolean isEmpty() {return numberOfElements == 0;}
        public void enqueue(Item value) {
            Arr[numberOfElements++] = value;
            resize();
        }
        public String toString() {
            String s = "| ";
            for (int i = 0; i < numberOfElements; i++) {
                s += Arr[i] + " | ";
            }
            StdOut.println(s);
            return s;
        }
        public Item dequeue() {
            Integer randomNumber = StdRandom.uniform(0,numberOfElements);
            Item dequeuedItem = Arr[randomNumber];
            Arr[randomNumber] = Arr[--numberOfElements];
            StdOut.println("Dequeue Item: " + dequeuedItem);
            return dequeuedItem;
        }
        public Item Sample() {
            Integer randomNumber = StdRandom.uniform(0,numberOfElements);
            Item sampledItem = Arr[randomNumber];
            StdOut.println("Sample Item: " + sampledItem);
            return sampledItem;
        }
        public void resize() {
            if (numberOfElements > 3 * ArrSize / 4)
            {
                int newSize = 2 * ArrSize;
                Item[] newArr = (Item[]) new Object[newSize];
                for (int i = 0; i < numberOfElements; i++) {
                    newArr[i] = Arr[i];
                }
                Arr = newArr;
                ArrSize = newSize;
            } else if (numberOfElements < ArrSize / 4)
            {
                int newSize = ArrSize/4;
                Item[] newArr = (Item[]) new Object[newSize];
                for (int i = 0; i < numberOfElements; i++) {
                    newArr[i] = Arr[i];
                }
                Arr = newArr;
                ArrSize = newSize;
            }
        }
        // Iterable Implementation
        @Override
        public Iterator<Item> iterator()
        {  return new RandomQueueIterator();  }
        private class RandomQueueIterator implements Iterator<Item>
        {
            // Class Attributes or Instan
            Item current;
            int trav = 0;
            Item[] iterationArray;
            public RandomQueueIterator() {
                current = Arr[trav];
                iterationArray = (Item[]) new Object[numberOfElements];
                duplicateArray();
                shuffle();
            }
            // copies current Arr into Iteration Array
            private void duplicateArray() {
                for (int i = 0; i < numberOfElements; i++) {
                    iterationArray[i] = Arr[i];
                }
            }
            // shuffle the IterationArray
            private void shuffle() {
                for (int i = 0; i < numberOfElements; i++) {
                    // Generate Random Index
                    int randomNumber = StdRandom.uniform(0,i+1);
                    // Swamp elements
                    Item temp = iterationArray[i];
                    iterationArray[i] = iterationArray[randomNumber];
                    iterationArray[randomNumber] = temp;
                }
            }

            public boolean hasNext()
            {  return trav < numberOfElements;  }
            public void remove() { }
            public Item next()
            {
                Item item = iterationArray[trav++];
                return item;
            }
        }
    }
    public static void main(String[] args) {
        RandomQueue<String> queue = new RandomQueue<>();
        queue.enqueue("a");
        queue.enqueue("b");
        queue.enqueue("c");
        queue.enqueue("d");
        queue.enqueue("e");
        queue.enqueue("f");
        queue.toString();
        queue.dequeue();
        queue.toString();
        queue.Sample();
        queue.toString();
        for (var i : queue) {
            StdOut.println(i);
        }
    }
}
```