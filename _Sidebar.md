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




