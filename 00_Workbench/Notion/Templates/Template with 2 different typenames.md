---
notion-id: 16974275-8ce5-813c-aec7-d08e5694cdea
modified: 2025-12-19 20:43:54
---
```c++
template <typename LHST, typename RHST>
auto tf(const LHST& lhs, const RHST& rhs) {
    return lhs + rhs;
}

auto z = tf(std::string{ "asdasdasdsd" }, 'A');
    cout << z << endl;

    cout << typeid(z).name() << endl;
```
