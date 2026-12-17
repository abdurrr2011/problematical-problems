# Problem Link

https://codeforces.com/problemset/problem/443/A

# Solution

```python
import sys

def sol():
	input = sys.stdin.readline
	n = input().strip()
	n = [c for c in n if c.isalpha()]
	
	sys.stdout.write(f"{len(set(n))}")

if __name__ == "__main__":	
	sol()
```