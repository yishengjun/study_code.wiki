#include <stdio.h>

/*
1.链表反转
2.已知两个链表有序，合并后依然有序。
*/
struct Node {
	int data;
	Node *next;
};

void reverse(Node **head)
{
	if (head == NULL)
	{
		return ;
	}

	Node *pre, *cur, *next;

	pre = *head;
	cur = *head->next;
	while(cur)
	{
		next = cur->next;
		cur->next = pre;
		pre = cur;
		cur  = next;
	}

	*head->next = NULL;
	*head = pre;
	
}

Node *Merge(Node *head1, Node *head2)
{
	Node *head = NULL;
	Node *p1 = NULL; 
	Node *p2 = NULL;

	if (head1 == NULL)
	{
		return head2;
	}
	
}



