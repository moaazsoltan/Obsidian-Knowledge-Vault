---
tags:
aliases: 02a6e186-195c-41f1-9cad-2de2ad3fa1c4
created: 2025-08-11 02:16:20
modified: 2025-08-11 02:16:20
visit-later: true
parent:
---
# LeetCode Problems in CSharp
## [1768. Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/)
```cs
using System.Text;

public class Solution {
    public string MergeAlternately(string word1, string word2) {
        int i = 0;
        int j = 0;
        StringBuilder result = new StringBuilder();

        while (i < word1.Length || j < word2.Length) {
            if (i < word1.Length) result.Append(word1[i++]);
            if (j < word2.Length) result.Append(word2[j++]);
        }

        return result.ToString();
    }
}
```

## [1071. Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/)
```cs
  

public class Solution {
    private int GCD(int a, int b) {
        while (b != 0) {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }


    public string GcdOfStrings(string str1, string str2) {
        var combinedStr = str2+str1;

        if (str1+str2 != str2+str1) {
            return "";
        }

        var gcd_str = this.GCD(str1.Length, str2.Length);
	    return str1.Substring(0, gcd_str);
    }
}
```

## [1431. Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/)
> Use lists for this 
```cs
public class Solution {
    public IList<bool> KidsWithCandies(int[] candies, int extraCandies) {
        List<bool> result = new List<bool>();
        int maxCandies = 0;

        foreach (var candy in candies)
            maxCandies = Math.Max(candy, maxCandies);

        for (int i = 0; i < candies.Length; i++) {
            bool hasMost = candies[i] + extraCandies >= maxCandies;
            result.Add(hasMost);
        }

        return result;
    }
}
```

## [605. Can Place Flowers](https://leetcode.com/problems/can-place-flowers/)
```cs
public class Solution {

    public bool CanPlaceFlowers(int[] flowerbed, int n) {
        var len = flowerbed.Length;
        int flowerCounter = 0;
        for (int i = 0; i < len; i++) {
            bool left = i == 0 || flowerbed[i-1] == 0;
            bool right = i == len-1 || flowerbed[i+1] == 0;
            if (left && right && flowerbed[i] == 0) {
                flowerCounter++;
                flowerbed[i]= 1;
            }
        }
        return flowerCounter >= n;
    }
}
```

## [345. Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/)
```cs
public class Solution {

    public string ReverseVowels(string s) {

        List<char> vowels = new List<char>{'a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U'}
        List<char> vowelsToMove = new List<char>();

        foreach (char letter in s) {
            if (vowels.Contains(letter)) vowelsToMove.Add(letter);
        }
        // build new string here
        // Step 2: convert string to char array so we can modify it
        char[] result = s.ToCharArray();
        int j = vowelsToMove.Count - 1;
        for (int i = 0; i < result.Length; i++) {
            if (vowels.Contains(s[i])) {
                result[i] =  vowelsToMove[j--];
            }
        }
        return new String(result);
    }
}
```
## [151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)
```cs
using System.Text.RegularExpressions;

public class Solution {
    public string ReverseWords(string s) {
        string[] word = Regex.Split(s.Trim(), "\\s+");
        StringBuilder result = new StringBuilder();
        for (int i = 0; i < word.Length; i++) {
            result.Append(word[word.Length -1 -i]);
            if (i >= 0 && i != word.Length - 1) result.Append(" ");
        }
        return result.ToString();
    }
}
```
