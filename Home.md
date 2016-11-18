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

//
Node *Merge(Node *head1, Node *head2)
{
	Node *head = NULL;
	Node *p = NULL;
	Node *p1 = NULL; 
	Node *p2 = NULL;

	if (head1 == NULL)
	{
		return head2;
	}

	if (head2 == NULL)
	{
		return head1;
	}

	p1 = head1;
	p2 = head2;

	if (p1->data < p2->data)
	{
		head = p1;
		p1 = p1->next;
	}
	else
	{
		head = p2;
		p2 = p2->next;
	}

	p = head;

	while (p1 && p2)
	{
		if (p1->data < p2->data)
		{
			p->next = p1;
			p = p1;
			p1 = p1->next;
		}
		else
		{
			p->next = p2;
			p = p2;
			p2 = p2->next;
		}
	}

	if (p1)
	{
		p->next = p1;
	}

	if (p2)
	{
		p->next = p2;
	}

	return head;
	
}

// 递归
Node* MergeRecursive(Node*head1,Node*head2)
{
	if (head1 == NULL)
	{
		return head2;
	}

	if (head2 == NULL)
	{
		return head1;
	}

	Node *head = NULL;
	if (head1->data < head2->data)
	{
		head = head1;
		head->next = MergeRecursive (head1->next, head2);
	}
	else
	{
		head = head2;
		head->next = MergeRecursive(head1, head2->next);
	}

	return head;
	

}

// 检查链表是否有环
bool CheckCircle(Node *head)
{
	if (head == NULL)
	{
		return false;
	}

	Node *slow = head;
	Node *fast  = head;

	while (fast && fast->next)
	{
		slow = slow->next;
		fast = fast->next->next;
		if (slow == fast)
		{
			return true;
		}
	}

	return false;
	
}


std::string BigDataMultiple(std::string a, std::string b)
{
	unsigned int  uLenA = a.length();
	unsigned int  uLenB = b.length();

	if (!uLenA || !uLenB)
	{
		return "";
	}

	int iLen = uLenA;
	while (iLen-- >= 0)
	{
		if (!(a[iLen] >= '0' && a[iLen] <= '9'))
		{
			return "";
		}
	}

	iLen = uLenB;
	while (iLen-- >= 0)
	{
		if (!(a[iLen] >= '0' && a[iLen] <= '9'))
		{
			return "";
		}
	}

	
	unsigned int *pMidResult = (unsigned int *)malloc((uLenA + uLenB + 1)*sizeof(unsigned int));
	memset(pMidResult, 0, (uLenA + uLenB + 1)*sizeof(unsigned int));

	unsigned int i = 0; 
	unsigned int j = 0;
	for (; i < uLenA; i++)
	{
		for (j = 0; j < uLenB; j++)
		{
			pMidResult[i+j] += (a[i] - '0') * (b[j] - '0');
		}
	}

	for (i = 0; i < uLenA + uLenB; i++)
	{
		unsigned int tmp = pMidResult[i];
		pMidResult[i+1] += pMidResult[i]/10;
		pMidResult[i] = tmp % 10;
	}

	free(pMidResult);

	char *str = (char *)malloc(uLenA + uLenB + 1);
	iLen = uLenA + uLenB - 1;
	while (pMidResult[iLen--] == 0);

	i = 0;
	while (iLen>=0)
	{
		str[i++] = pMidResult[iLen] - '0';
	}

	std::string result = str;
	
	free(str);

	return result;

	

}

std::string BigDataMultiple(std::string a, std::string b)
{
	unsigned int  uLenA = a.length();
	unsigned int  uLenB = b.length();

	if (!uLenA || !uLenB)
	{
		return "";
	}

	int iLen = uLenA;
	while (iLen-- >= 0)
	{
		if (!(a[iLen] >= '0' && a[iLen] <= '9'))
		{
			return "";
		}
	}

	iLen = uLenB;
	while (iLen-- >= 0)
	{
		if (!(a[iLen] >= '0' && a[iLen] <= '9'))
		{
			return "";
		}
	}

	
	unsigned int *pMidResult = (unsigned int *)malloc((uLenA + uLenB + 1)*sizeof(unsigned int));
	memset(pMidResult, 0, (uLenA + uLenB + 1)*sizeof(unsigned int));

	unsigned int i = 0; 
	unsigned int j = 0;
	for (; i < uLenA; i++)
	{
		for (j = 0; j < uLenB; j++)
		{
			pMidResult[i+j] += (a[i] - '0') * (b[j] - '0');
		}
	}

	for (i = 0; i < uLenA + uLenB; i++)
	{
		unsigned int tmp = pMidResult[i];
		pMidResult[i+1] += pMidResult[i]/10;
		pMidResult[i] = tmp % 10;
	}

	free(pMidResult);

	char *str = (char *)malloc(uLenA + uLenB + 1);
	iLen = uLenA + uLenB - 1;
	while (pMidResult[iLen--] == 0);

	i = 0;
	while (iLen>=0)
	{
		str[i++] = pMidResult[iLen] - '0';
	}

	std::string result = str;
	
	free(str);

	return result;

	

}




