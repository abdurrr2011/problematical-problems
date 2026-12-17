# Problem Link

https://codeforces.com/problemset/submission/228/402588371

# Solution

```python
import sys

def sol():
	input = sys.stdin.readline
	n = list(map(int, input().split()))
	sys.stdout.write((f"{len(n) - len(set(n))}\n"))

if __name__ == "__main__":	
	sol()
```