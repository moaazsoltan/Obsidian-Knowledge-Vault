---
notion-id: 16974275-8ce5-81c8-9984-ef674214d2e3
modified: 2025-12-19 20:43:35
---
```c++
std::string s = "foo                   bar  baz";
    std::regex e("\\s+");
    std::regex_token_iterator<std::string::iterator> i(s.begin(), s.end(), e, -1);
    std::regex_token_iterator<std::string::iterator> end;
    std::vector<std::string> sliced;
    while (i != end)
        sliced.push_back(*i++);
    printContainer(sliced);
```
> [!note] 📌
> The =1 argument and what it means
> submatch
> the index of the submatch that should be returned. "0" represents the entire match, and "-1" represents the parts that are not matched (e.g, the stuff between matches).