比较以下几段代码：

```python
def fab(max):
  n, a, b = 0, 0, 1
  while n < max:
    print b
    a, b = b, a + b
    n = n + 1
```
没有返回值，不方便调用


```python
def fab(max):
  n, a, b = 0, 0, 1
  L = []
  while n < max:
    L.append(b)
    a, b = b, a + b
    n = n + 1
  return L
```
List占用空间会随着max值得变大而不断增加


```python
class Fab(object):
  def __init__(self, max):
    self.max = max
    self.n, self.a, self.b = 0, 0, 1


  def __iter__(self):
    return self


  def next(self):
    if self.n < self.max:
      r = self.b
      self.a, self.b = self.b, self.a + self.b
      self.n = self.n + 1
      return r
    raise StopIteration()
```
把 fab 函数改写为一个支持 iterable 的 class，Fab 类通过 next() 不断返回数列的下一个数，内存占用始终为常数，但是代码远远没有第一版的 fab 函数来得简洁。

```python
def fab(max): 
  n, a, b = 0, 0, 1 
  while n < max: 
    yield b 
    a, b = b, a + b 
    n = n + 1 
```
和第一版相比，仅仅把 print b 改为了 yield b，就在保持简洁性的同时获得了 iterable 的效果。

Reference:

[Python yield 使用浅析](https://www.ibm.com/developerworks/cn/opensource/os-cn-python-yield/)