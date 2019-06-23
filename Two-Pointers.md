Three types of Two Pointer Questions:
1. **两个pointers从头往后走 (sliding window)：**
   * Linkedlist
   * Array
   * Examples:
      1. https://leetcode.com/problems/fruit-into-baskets/submissions/
      2. https://leetcode.com/problems/longest-substring-without-repeating-characters/
```java
"Fruit Basket"
class Solution {
    public int totalFruit(int[] tree) {
        int curCount = 0;
        int res = 0;
        HashMap<Integer, Integer> basket = new HashMap<>();
        int right = 0;
        
        for (int left = 0; left < tree.length; left ++) {
            while (right < tree.length && basket.size() <= 2) {
                basket.put(tree[right], basket.getOrDefault(tree[right], 0)+1);
                curCount ++;
                right ++;
            }
            if (basket.size() > 2) {
                // remove left pointer
                int count = basket.get(tree[left])-1;
                curCount --;
                if (count == 0) {
                    basket.remove(tree[left]);
                } else {
                    basket.put(tree[left], count);
                }
            }
            res = Math.max(res, curCount);
          
        }
        return res;
    }
}
```
***
```java
"Longest Substring Without Repeating Characters"
class Solution {
    public int lengthOfLongestSubstring(String s) {
        
        if (s == null || s.length() == 0) {
            return 0;
        }
        // allocate an array to store the chars that we met
        int[] chars = new int[128];
        int res = Integer.MIN_VALUE;
        int right = 0;
        for (int i = 0; i < s.length(); i ++) {
            while (right < s.length() && chars[s.charAt(right)] == 0 ) {
                // recording
                chars[s.charAt(right)] = 1;
                right ++;
            }
            res = Math.max(res, right-i);
            chars[s.charAt(i)] = 0;
        }
        
        return res;
    }
}
```

* 注意当题目中有most/at most，primary pointer is right pointer。(you can also use the left as primary but be sure to check the restrictions posed in the question)
   * https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters
```java

class Solution {
    public int lengthOfLongestSubstringKDistinct(String s, int k) {
        if (s == null || s.length() == 0 || k == 0) {
            return 0;
        }

        char[] source = s.toCharArray();
        int r = 0;
        int[] freq = new int[128];
        int distinct = 0, res = Integer.MIN_VALUE;
        
        for (int l = 0; l < source.length; l ++) {
            while (r < source.length) {
                freq[source[r]] ++;
                if (freq[source[r]] == 1) {
                    distinct ++;
                }
                if (distinct <= k) {
                    res = Math.max(res, r-l+1);
                    r++;
                }
                else {
                    r++;
                    break;
                }

            }
            if (freq[source[l]] == 1) {
                distinct --;
            }
            // move left pointer
            
            freq[source[l]] --;
        }
        return res;
    }
}
```
Alternatively (right pointer as primary)
```java
class Solution {
    public int lengthOfLongestSubstringKDistinct(String s, int k) {
        if (s == null || s.length() == 0 || k == 0) {
            return 0;
        }

        char[] source = s.toCharArray();
        int l = 0;
        int[] freq = new int[128];
        int distinct = 0, res = Integer.MIN_VALUE;
        
        for (int r = 0; r < source.length; r ++) {
            freq[source[r]] ++;
            if (freq[source[r]] == 1) {
                distinct ++;
            }
            while (distinct > k) {
                if (freq[source[l]] == 1) {
                    distinct --;
                }
                // move left pointer
            
                freq[source[l]] --;
                l ++;
            }
            res = Math.max(res, r-l+1);
        }
        return res;
    }
}
```
***

2. **两个pointers从两头往中间走：**
   * Array (n-sum)
***
3. **两个pointers控制两个不同的数组或链表：**
   * Merge
   * Example https://leetcode.com/problems/partition-list/
```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode partition(ListNode head, int x) {
        if (head == null) return null;
        
        // remember to create dummy node for most singly linkedlist question
        ListNode dummyBefore = new ListNode(0);
        ListNode dummyAfter = new ListNode(0);
        ListNode tmpAfter = dummyAfter;
        ListNode tmpBefore = dummyBefore;
        while (head != null) {
            if (head.val < x) {
                tmpBefore.next = head;
                tmpBefore = head;
            } else {
                dummyAfter.next = head;
                dummyAfter = head;
            }
            head = head.next;
        }
        
        // combine
        dummyAfter.next = null;
        tmpBefore.next = tmpAfter.next;
        return dummyBefore.next;
    }
}
```
***