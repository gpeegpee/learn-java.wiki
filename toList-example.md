```
public static <T> List<T> singletonList(T o) -> return new SingletonList<>(o)
```
* Collections.singletonList: return immutable list containing one element (불변)

```
public static <T> List<T> asList(T... a) -> new ArrayList<>(a);
```

* Arrays.asList: return ArrayList with fixed size.