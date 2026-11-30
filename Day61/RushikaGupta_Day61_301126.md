# Description of Solution
We start by counting the number of hamsters in both positions, and then we run our operations till they both meet the required count. For each operation, we run it based on which category of hamsters is more. We then transform that category to opposite category and change the numbers of their count, and add 1 to the number of steps.

# Solution
```
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int n;
    cin >> n;

    char positions[n];

    int lower = 0;
    int upper = 0;

    for (int i = 0; i < n; i++)
    {
        cin >> positions[i];
        if (positions[i] == 'x')
        {
            lower++;
        }
        else
        {
            upper++;
        }
    }

    int req = n / 2;

    int steps = 0;
    int i = 0;

    while (req != lower && req != upper)
    {
        if (req < lower)
        {
            if (positions[i] == 'x')
            {
                positions[i] = 'X';
                lower--;
                upper++;
                steps++;
            }
        }
        else
        {
            if (positions[i] == 'X')
            {
                positions[i] = 'x';
                lower++;
                upper--;
                steps++;
            }
        }
        i++;
    }

    cout << steps << endl;

    for (int i = 0; i < n; i++)
    {
        cout << positions[i];
    }

    return 0;
}
```