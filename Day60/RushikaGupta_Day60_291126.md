# Description of the Solution
We start by checking for the lucky numbers from the right. In each iteration, we match all the combinations for the last digits, and reduce them from the number if found. If the digits do not match any combination then we set the boolean to false and break out of the loop. We return output based on the value of the boolean.

# Solution
```
#include <bits/stdc++.h>
using namespace std;

int main()
{
    long long n;
    cin >> n;

    bool isMagic = true;

    while (n)
    {
        if (n % 10 == 1)
        {
            n /= 10;
        }
        else if (n % 100 == 14)
        {
            n /= 100;
        }
        else if (n % 1000 == 144)
        {
            n /= 1000;
        }
        else
        {
            isMagic = false;
            break;
        }
    }

    cout << (isMagic ? "YES" : "NO");

    return 0;
}
```