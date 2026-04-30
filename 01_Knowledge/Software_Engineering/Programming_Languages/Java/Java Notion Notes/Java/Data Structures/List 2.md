---
modified: 2026-02-17 11:15:19
---
```Java
public static void main(String[] args) {
        String[] myStringArray = new String[] {"what", "is", "your", "name"};
        // List from array
        List<String> list = Arrays.asList(myStringArray);
        StdOut.println(list);
        // Building a list
        ArrayList<String> testVector = new ArrayList<>( );
        testVector.add("hi");
        testVector.add("my");
        testVector.add("name");
        testVector.add("is");
        // list to array
        String[] myVectoArray = testVector.toArray(new String[0]);
        StdOut.println(myVectoArray.getClass());
        String[] test = new String[1];
        StdOut.println(test.getClass());
    }
```

> [!important] Lists are like a vector made for rapid insert or delete operations. Does not support Random access
```Java
ArrayList<String> testVector = new ArrayList<>(Arrays.asList("1", "2"));
```
```Java
List<Whatever> yourList = new ArrayList<>();
```
```Java
yourList.toArray(new Whatever[0]);
```
```Java
yourList.toArray(Whatever::new)
```