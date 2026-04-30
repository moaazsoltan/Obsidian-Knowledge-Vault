---
modified: 2025-12-10 11:09:58
---
```Java
Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < 10000; i++) {
            int number = StdRandom.uniform(0,10);
            map.put(number, map.getOrDefault(number, 0) + 1);
        }
        // using for-each loop for iteration over Map.entrySet()
        for (Map.Entry<Integer,Integer> entry : map.entrySet())
            System.out.println("Key = " + entry.getKey() +
                    ", Value = " + entry.getValue());
```