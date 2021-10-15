# Tooling

## Contexts

Takes care calling all of these in when entering. 

```python
contexts = Contexts(live_src, store)
with contexts:
   live_src # is in the enter now! -- don't even need to do a contexts.live_src!
```

# live_src storage interface options

Assuming everything that should be in a context is in a context, we have several choices to source-to-store only:

## live_src is a non-mapping iterable

If `live_src` is an iterable, it could make sense to use `extend`:

```python
store.extend(live_src)  # this 
```

Critique: An extend is never destructive. If updating `store` with the `live_src` feed could have the effect 
of replacing some values of existing keys, `extend` may be less appropriate. 

`update` would be more appropriate, but only if both store and live_src are mapping-like. 
Both mappings and sets have an update, and they both replace in some sense, but it gets muddy so we might avoid that.

One could also consider `store += live_src`, but again, `+` is ambiguous, so is this a good option. 

In the context of live stream storage, we usually index by strictly monotonous time, so we shouldn't ever have to replace anything in `store`.
For that reason, `extend` seems appropriate enough. 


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


```python


```