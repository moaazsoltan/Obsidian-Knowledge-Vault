---
notion-id: 16974275-8ce5-81b5-9ce3-e632489bcde1
modified: 2025-12-19 20:43:39
---

```c++
std::vector<std::string> slice_string(std::string str, std::string regEx)
{
    std::vector<std::string> slicedString;
    std::regex e(regEx);
    std::regex_token_iterator<std::string::iterator> i(str.begin(), str.end(),e,-1);
    std::regex_token_iterator<std::string::iterator> end;

    while (i != end)
        slicedString.push_back(*i++);

    return slicedString;
}
```
```c++
void tokenize(string s, string del = " ")
{
    int start = 0;
    int end = s.find(del);
    while (end != -1) {
        cout << s.substr(start, end - start) << endl;
        start = end + del.size();
        end = s.find(del, start);
    }
    cout << s.substr(start, end - start);
}
int main(int argc, char const* argv[])
{
    // Takes C++ string with any separator
    string a = "tomato-chicken-gas-ball";
    tokenize(a, "-");
    cout << endl;
    return 0;
        
}
```