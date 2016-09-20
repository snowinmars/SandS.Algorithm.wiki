# SearchingAlgorithm

If ``isPresorted`` is ``true``, method will not be checks, is list already sorted. Otherwise, it will check it, and if list is not sorted, it will sort it with <a href="https://github.com/snowinmars/SandS.Algorithm/wiki/SortingAlgorithm">SortingAlgorithm.MergeSort</a>, and then do binary search.

```csharp
public static int Binary<T>(IList<T> list, T sreachingItem, bool isPresorted = false)
    where T : IComparable
```