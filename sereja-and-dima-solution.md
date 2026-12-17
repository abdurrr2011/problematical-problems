# Problem Link

https://codeforces.com/contest/381/problem/A

# Solution

```python
import sys

def sol():
	input = sys.stdin.readline
	n = int(input())
	arr = list(map(int, input().split()))
	s = 0
	d = 0
	low = 0
	high = n - 1
		
	for i in range(n):
		if i % 2 == 0:
			if arr[low] <= arr[high]:
				s += arr[high]
				high -= 1
			else:
				s += arr[low]
				low += 1
		else:
			if arr[low] <= arr[high]:
				d += arr[high]
				high -= 1
			else:
				d += arr[low]
				low += 1
			
	sys.stdout.write(f"{s} {d}\n")
		
if __name__ == "__main__":	
	sol()
```