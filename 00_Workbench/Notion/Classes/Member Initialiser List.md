---
notion-id: 16974275-8ce5-811c-a8e9-e64c2c1d59e8
modified: 2025-12-19 20:41:30
---
> Why Should use it?
It is cleaner. More efficient as otherwise you technically use the default constructor first, toss it away then add in the new class member values.
Avoid creating an Entity twice, basically. 

```c++
class Entity{
private:
    std::string m_Name;
    int m_score;
public:
    // order of Initializer list items matters!
    Entity()
    : m_Name("Unknown"), m_score(0)
    {
    }
};
```