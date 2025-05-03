# Python intermediate notes
> various notes
## python function argument
**function argument**
> function argument with default value
```
def func(a=1, b=2, c=3)
```
**function unlimited argument**
> consider add function that get various number of inputs
> add(1,2,3), add(1,4)
```
def func(*my_arg):
   print(my_arg[0], my_arg[1])
```
**function unlimited argument with keyword**
> we want to input unlimited argument with key word
```
def func_kw(**kw):
  kw.get("key")
  kw["second_key"]

func(key=2, second_key=3);
```