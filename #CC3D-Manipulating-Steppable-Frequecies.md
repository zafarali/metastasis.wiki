If you decide to change the frequency of execution of a `Steppable` you can do something like:

```python
def step(self,mcs):
  # your code here
  if mcs>1000:
    self.frequency = 500
```