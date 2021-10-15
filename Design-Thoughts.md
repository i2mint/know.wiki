# Tooling

## Contexts

Takes care calling all of these in when entering. 

```python
contexts = Contexts(live_src, store)
with contexts:
   live_src # is in the enter now! -- don't even need to do a contexts.live_src!
```

# live_src storage interface options

In the following code we're assuming everything that should be in a context is in a context, 
we have several choices to source-to-store only.

Note: Tools/ideas for this in [dol.appendable](https://github.com/i2mint/dol/blob/master/dol/appendable.py).

## storing live_src data

### live_src is a mapping
If `live_src` is a mapping, we're just copying data from `live_src` to `store`, so the appropriate instruction would be:

```python 
store.update(live_src)
```

### live_src is a non-mapping iterable (e.g. stream of "slabs" of data)

`live_src` doesn't have to be a mapping for `update` to work. 
An iterable of `(key, value)` pairs would suffice. 
So one solution is to transform `live_src` to be such a key-value iterable then use `update`. 

Transforming a stream into a mapping is here only meant to service the store's concern. 
We shouldn't have `live_src` adapt itself. 
Either we adapt the store (see later) or, at the very least, we do this work in the middleware:

```python
live_kvs = map(item2kv, live_src)
store.update(live_kvs) 
```

Critique: We wouldn't really use a mapping in the full sense (don't need/have a `__len__` or `__contains__`, just 
a `__iter__` and `__getitem__`). 


If instead we adapted the store to receive a stream of items, 
it would make sense for the store to have a `extend` method 
(see [dol.appendable](https://github.com/i2mint/dol/blob/master/dol/appendable.py) for tools to do that):

```python
store.extend(live_src)
```

Critique: An extend is never destructive. If updating `store` with the `live_src` feed could have the effect 
of replacing some values of existing keys, `extend` may be less appropriate. 

How about `update` here too?
Both mappings and sets have an update, and they both replace in some sense, but lines are a bit blurred there so we might avoid that.

One could also consider `store += live_src`, but again, `+` is ambiguous, so is this a good option. 

In the context of live stream storage, we usually index by strictly monotonous time, so we shouldn't ever have to replace anything in `store`.
For that reason, `extend` seems appropriate enough. 

## Misc

Another option, that would hide the details of "is it a mapping or a non-mapping iterable"?

```python
# add a `__call__` to `store` and do:
map(store, live_src)
```


# live_src consumers



```python


```


```python


```


```python


```


```python


```


```python


```