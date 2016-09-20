Sup. Here's some docs for SandS algorithm library. I don't think, it will be big, I just wanna take all my usefull code in one place.

Library is separated to small packages, you can see full list of it <a href="https://www.nuget.org/packages?q=sands">here</a>. I did this due to I don't want to update, f.e., sorting package if I made changes only in extension package.

There's meta-packages ``SandS.Algorithms.Extensions`` and ``SandS.Algorithms.Library``, that includes all packages, that starts with its' prefix. You can install meta-packages if you want, or you can install only what you exactly need.

If you uses Random in C# code, beware, that SandS.Algorithm.Common contains Random inside.

Licensed under GNU/GPL.

If you have any questions - <a href="mailto:stuff4work@yandex.ru">write me</a>.