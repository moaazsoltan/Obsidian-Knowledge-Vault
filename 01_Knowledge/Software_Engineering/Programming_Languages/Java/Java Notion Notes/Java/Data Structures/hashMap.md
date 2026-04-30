---
modified: 2026-02-04 17:25:12
---
```Java
public static void main(String[] args) {
        int[] testArray = {1,2,3,4};
        System.out.println(containsDuplicate(testArray));
        Map<String,Integer> testMap = new HashMap<String,Integer>();
        testMap.put("Tomato", 1);
        testMap.put("juice", 1);
        testMap.put("egg", 1);
        testMap.put("Potato", testMap.getOrDefault("Potato",0)+1);
        testMap.put("Potato", testMap.computeIfAbsent("Armagedon"));
        System.out.println(testMap.get("Potato"));

    }
```
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Data Structures/hashMap/Iterating Map with foreach]]