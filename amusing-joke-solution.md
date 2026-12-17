# Problem Link

https://codeforces.com/problemset/problem/141/A

# Solution

```python
import sys

def sol():
	input = sys.stdin.readline
	first = input().strip()
	second = input().strip()
	third = input().strip()
	
	if sorted(list(first + second)) == sorted(list(third)):
		sys.stdout.write(f"YES\n")
	else:
		sys.stdout.write(f"NO\n")

if __name__ == "__main__":	
	sol()
```