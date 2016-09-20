# Generator

## Isbn10Generator
Generate new Isbn in 10-digit format. Can validate Isbn by regex ``^ISBN(-1(?:0))?:?\x20(?=.{13}$)(?:[0-7]|8[0-9]|9[0-4]|9(?:[5-8][0-9]|9[0-3])|99[4-8][0-9]|999[0-9][0-9])-\d{1,7}-\d{1,7}-[\dX]$``

Example:

```csharp
Isbn10Generator generator = new Isbn10Generator();

for (int i = 0; i < 10; i++)
{
    Console.WriteLine(generator.Generate());
}
```

Output:
>ISBN 9983-27-480-9

>ISBN 974-878-965-9

>ISBN 89-347-8636-1

>ISBN 972-444-882-7

>ISBN 983-810-609-7

>ISBN 99972-87-86-X

>ISBN 3-6406-1022-9

>ISBN 986-872-556-9

>ISBN 972-122-741-2

>ISBN 9944-95-805-0

## IssnGenerator

Generate new Issn in 8-digit format. Can Validate Issn by regex ``^ISSN\x20(?=.{9}$)\d{4}([- ])\d{3}(\d|X)$``.

Example:

```csharp
IssnGenerator generator = new IssnGenerator();

for (int i = 0; i < 10; i++)
{
    Console.WriteLine(generator.Generate());
}
```

Output:
