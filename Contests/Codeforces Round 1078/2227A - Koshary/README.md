# 2227A - Koshary

## Platform

Codeforces

## Verdict

Accepted

## Languages

- Java
- C++

---

# Problem Idea

We are given two integers `x` and `y`.

We need to determine whether at least one of them is even.

- If either `x` or `y` is even → print `"YES"`
- Otherwise → print `"NO"`

---

# Approach

For every test case:

1. Read `x` and `y`
2. Check:
   ```text
   x % 2 == 0 OR y % 2 == 0
   ```
3. If condition is true:
   ```text
   YES
   ```
4. Else:
   ```text
   NO
   ```

---

# Complexity

### Time Complexity

```text
O(t)
```

### Space Complexity

```text
O(1)
```

---

# Java Solution

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        int t = scanner.nextInt();

        for (int i = 0; i < t; i++) {

            int x = scanner.nextInt();
            int y = scanner.nextInt();

            if (x % 2 == 0 || y % 2 == 0) {
                System.out.println("YES");
            }
            else {
                System.out.println("NO");
            }
        }

        scanner.close();
    }
}
```

---

# C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {

    int t;
    cin >> t;

    while (t--) {

        int x, y;
        cin >> x >> y;

        if (x % 2 == 0 || y % 2 == 0) {
            cout << "YES" << endl;
        }
        else {
            cout << "NO" << endl;
        }
    }

    return 0;
}
```

---

# Profiles

- Codeforces: https://codeforces.com/profile/Shailu_03
- GitHub: https://github.com/Shailendra0320
