Sort a linked list in O(n log n) time using constant space complexity.

Example
Given 1->3->2->null, sort it to 1->2->3->null.
### 思路 ###
    + 要求 O(nlgn)的时间复杂度，使用mergeSort，快慢指针找到终点。
    + 每次二分完成要断成两个链表
```python
"""
Definition of ListNode
class ListNode(object):

    def __init__(self, val, next=None):
        self.val = val
        self.next = next
"""
class Solution:
    """
    @param: head: The head of linked list.
    @return: You should return the head of the sorted linked list, using constant space complexity.
    """
    def sortList(self, head):
        # write your code here
        if not head:
            return None
        return self.mergeSort(head)

    def mergeSort(self, head):
        if head == None or head.next == None:
            return head

        fast = head
        slow = head
        while fast.next != None and fast.next.next != None:
            fast = fast.next.next
            slow = slow.next
        mid = slow.next
        slow.next = None

        list1 = self.mergeSort(head)
        list2 = self.mergeSort(mid)
        return self.mergeList(list1, list2)
        
    def mergeList(self, list1, list2):
        if list1 == None:
            return list2
        if list2 == None:
            return list1

        dummy = ListNode(0)
        head = dummy

        while list1 != None and list2 != None:
            if list1.val < list2.val:
                head.next = list1
                list1 = list1.next
            else:
                head.next = list2
                list2 = list2.next
            head = head.next

        if list1 != None:
            head.next = list1
        if list2 != None:
            head.next = list2
        return dummy.next
```