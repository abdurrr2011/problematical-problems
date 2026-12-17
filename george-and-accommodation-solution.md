# Problem Link

https://codeforces.com/problemset/problem/467/A

# Solution

```python
import sys

def sol():
	input = sys.stdin.readline
	ans = 0
	
	for _ in range(int(input())):
		p, q = map(int, input().split())
		if q - p >= 2:
			ans += 1
	
	sys.stdout.write(f"{ans}\n")

if __name__ == "__main__":	
	sol()
```