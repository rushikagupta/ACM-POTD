# Description of Solution
We use a string to store the actual keyboard letters, and then input the input string and direction of movement. Now for each character we first find it's original position on the keyboard, and then based on which direction the text is to be moved, we output the character next to it, or the previous one.

# Solution
```
#include <bits/stdc++.h>
using namespace std;

int main()
{
    string keyboard = "qwertyuiopasdfghjkl;zxcvbnm,./";
    char dir;
    cin >> dir;
    string input;
    cin >> input;
    int n = input.size();

    for (int i = 0; i < n; i++)
    {
        int ind;
        for (int j = 0; j < 30; j++)
        {
            if (keyboard[j] == input[i])
            {
                ind = j;
                break;
            }
        }
        cout << (dir == 'R' ? keyboard[ind - 1] : keyboard[ind + 1]);
    }

    return 0;
}

```