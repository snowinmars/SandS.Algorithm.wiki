# FastObjectAllocator

See more at youtube.com/watch?v=BNVP9FJXY6A

So do not use it, until you will be strongly forced to optimize your generic collection filling.

Example:

```csharp
public class User
{
}

internal class Program
{
    private static void Main(string[] args)
    {
        User user = FastObjectAllocator<User>.New();
    }
}
```

