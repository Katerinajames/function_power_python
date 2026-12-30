# Power Function

A fast, recursive implementation of exponentiation in Python using exponentiation by squaring.

## Features

- Handles positive, negative, and zero exponents
- Runs in O(log n) time instead of O(n)
- No external dependencies

## Usage

```python
def power(x, n):
    if n == 0:
        return 1
    if n < 0:
        return 1 / power(x, -n)
    if n % 2 == 0:
        half = power(x, n // 2)
        return half * half
    else:
        return x * power(x, n - 1)

print(power(10, 2))   # 100
print(power(2, 10))   # 1024
print(power(2, -3))   # 0.125
