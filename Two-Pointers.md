Three types of Two Pointer Questions:
1. **两个pointers从头往后走 (sliding window)：**
   * Linkedlist
   * Array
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