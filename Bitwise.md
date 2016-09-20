# Bitwise

## GetNextBit
Parse uint to bool array:

```csharp
[Theory]
// 512 in dec is 10 0000 0000 in bin
[InlineData(512, new[] { true, false, false, false, false, false, false, false, false, false, })]
// 513 in dec is 10 0000 0001 in bin
[InlineData(513, new[] { true, false, false, false, false, false, false, false, false, true, })]
public void GetNextBitMustWorkCorrectly(uint num, bool[] bits)
{
    bool[] numbits = BitwiseOperation.GetNextBit(num).ToArray();

    Assert.Equal<bool[]>(bits, numbits);
}
```

## BitArraySum

<img src="http://www.hostpic.org/images/1609201803400105.png"/>

This method cut overflow.

```csharp
[Theory]
[InlineData(new[] { false }, new[] { false }, new[] { false })] // 0 + 0 = 0
[InlineData(new[] { false }, new[] { true, }, new[] { true, })] // 0 + 1 = 1
[InlineData(new[] { true, }, new[] { false }, new[] { true, })] // 1 + 0 = 1
[InlineData(new[] { true, }, new[] { true, }, new[] { false })] // 1 + 1 = 0
[InlineData(new[] { true, true, false, false }, new[] { true, true, false, false }, new[] { true, false, false, false })] // 1100 + 1100 = 1000
[InlineData(new[] { true, true, true, true, true, true, true, }, new[] { true, true, false, false, false, true, false }, new[] { true, true, false, false, false, false, true, })] // 111 1111 + 110 0010 = 110 0001
public void BitArraySumMustWorkCorrectly(bool[] lhs, bool[] rhs, bool[] result)
{
    bool[] output = BitwiseOperation.BitArraySum(lhs, rhs);

    Assert.Equal<bool[]>(result, output);
}
```

## BitArrayMultiple

<img src="http://www.hostpic.org/images/1609201803400105.png"/>

This method does not ignore overflow.

```csharp
[Theory]
[InlineData(new[] { false, }, new[] { false, }, new[] { false, })] // 0 * 0 = 0
[InlineData(new[] { false, }, new[] { true, }, new[] { false, })] // 0 * 1 = 0
[InlineData(new[] { true, }, new[] { false, }, new[] { false, })] // 1 * 0 = 0
[InlineData(new[] { true, }, new[] { true, }, new[] { true, })] // 1 * 1 = 1
[InlineData(new[] { true, true, }, new[] { true, false, }, new[] { true, true, false, })] // 11 * 10 = 110
[InlineData(new[] { true, true, true, true, false, true, true, }, new[] { true, false, false, false, false, false, false, false, true, false, }, new[] { true, true, true, true, false, true, true, false, true, true, true, true, false, true, true, false, })] // 111 1011 * 10 0000 0010 = 1111 0110 1111 0110
public void BitArrayMultipleMustWorkCorrectly(bool[] lhs, bool[] rhs, bool[] result)
{
    bool[] output = BitwiseOperation.BitArrayMultiple(lhs, rhs);

    Assert.Equal<bool[]>(result, output);
}
```

## BitArraySubtract

<img src="http://www.hostpic.org/images/1609201803400105.png"/>

Now this method is almost not working: it throws exception when array length are not same.

```csharp
        [Theory]
        [InlineData(new[] { false, }, new[] { false, }, new[] { false, })] // 0 - 0 = 0
        [InlineData(new[] { false, }, new[] { true, }, new[] { true, })] // 0 - 1 = 1
        [InlineData(new[] { true, }, new[] { false, }, new[] { true, })] // 1 - 0 = 1
        [InlineData(new[] { true, }, new[] { true, }, new[] { false, })] // 1 - 1 = 0
        [InlineData(new[] { true, true, false, false, }, new[] { true, true, false, }, new[] { true, true, false, })] // 1100 - 110 = 110
        [InlineData(new[] { true, false, false, false, false, false, false, true, }, new[] { true, false, false, false, true, }, new[] { true, true, true, false, false, false, false, })] // 1000 0001 - 1 0001 = 111 0000

        public void BitArraySubtractMustWorkCorrectly(bool[] lhs, bool[] rhs, bool[] result)
        {
            bool[] output = BitwiseOperation.BitArraySubtract(lhs, rhs);

            Assert.Equal<bool[]>(result, output);
        }
```

## BitArrayRightShift

This method ignore overflow. Now there's no left shift method.

```csharp
[Theory]
[InlineData(new[] { false, }, new[] { false, }, 1)] // 0 > 1 = 0
[InlineData(new[] { true, }, new[] { false, }, 1)] // 1 > 1 = 0
[InlineData(new[] { true, true, }, new[] { true, }, 1)] // 11 > 1 = 1
[InlineData(new[] { true, true, false, true, false, true, true, true, false, true, true, false, false, true, true, false, true, false, false, false, true, false, true, true, true, false, true, true, false, true, true, }, new[] { false, }, 31)] // 110 1011 1011 0011 0100 0101 1101 1011 > 31 = 0
public void BitArrayRightShiftMustWorkCorrectly(bool[] num, bool[] bits, int shift)
{
    bool[] output = BitwiseOperation.BitArrayRightShift(num, shift);

    Assert.Equal<bool[]>(bits, output);
}
```

## Invert

This method swap 1 and 0.

```csharp
[Theory]
[InlineData(new[] { false, }, new[] { true, })] // 0 -> 1
[InlineData(new[] { true, }, new[] { false, })] // 1 -> 0
[InlineData(new[] { true, true, }, new[] { false, false, })] // 11 -> 00
[InlineData(new[] { true, true, false, true, false, true, true, true, false, true, true, false, false, true, true, false, true, false, false, false, true, false, true, true, true, false, true, true, false, true, true, }, new[] { false, false, true, false, true, false, false, false, true, false, false, true, true, false, false, true, false, true, true, true, false, true, false, false, false, true, false, false, true, false, false, })] // 1101011101100110100010111011011 -> 0010100010011001011101000100100

public void InvertMustWorkCorrectly(bool[] num, bool[] bits)
{
    bool[] output = BitwiseOperation.Invert(num);

    Assert.Equal<bool[]>(bits, output);
}
```

## IsPowerOfTwo

On 0 return false.

```csharp
[Theory]
[InlineData(0, false)]
[InlineData(1, true)]
[InlineData(2, true)]
[InlineData(3, false)]
[InlineData(4, true)]
[InlineData(7, false)]
[InlineData(8, true)]
[InlineData(9, false)]
[InlineData(127, false)]
[InlineData(217, false)]
[InlineData(219, false)]
[InlineData(12587495, false)]
[InlineData(4294967296, true)]
[InlineData(4294907296, false)]
[InlineData(3221225472, false)]
public void IsPowerOfTwoMustWorkCorrectly(ulong v, bool result)
{
    Assert.Equal<bool>(result, BitwiseOperation.IsPowerOfTwo(v));
}
```

## NextPowerOfTwo

Compute next highest power of 2, f.e. for 114 it returns 128.

```csharp
[Theory]
[InlineData(0, 1)]
[InlineData(1, 2)]
[InlineData(2, 4)]
[InlineData(3, 4)]
[InlineData(4, 8)]
[InlineData(7, 8)]
[InlineData(8, 16)]
[InlineData(9, 16)]
[InlineData(127, 128)]
[InlineData(217, 256)]
[InlineData(219, 256)]
[InlineData(12587495, 16777216)]
[InlineData(1073741824, 2147483648)]
[InlineData(1073701824, 1073741824)]
public void NextPowerOfTwoMustWorkCorrectly(ulong num, ulong result)
{
    Assert.Equal<ulong>(result, BitwiseOperation.NextPowerOfTwo(num));
}
```

## UnaryMinus

By the strict definition of negative number in binary system, method has return numbers like this:
``-111 1000 = 1111 1111 1111 1111 1111 1111 1000 1000``, due to ``111 1000 + 1111 1111 1111 1111 1111 1111 1000 1000 = 0`` (overflow).

This method cut left unnecessary part of number. For me now it is convenient now. I.e. ``-111 1000 = 000 1000``

```csharp
[Theory]
[InlineData(new[] { false, }, new[] { false, })] // -0 = 0
[InlineData(new[] { true, }, new[] { true,  })] // -1 = 1
[InlineData(new[] { true, false, }, new[] { true, false, })] // -10 = 10
[InlineData(new[] { true, true, true, true, false, false, false, }, new[] { false, false, false, true, false, false, false,  })] // -111 1000 = 000 1000
public void UnaryMinusMustWorkCorrectly(bool[] num, bool[] result)
{
    bool[] output = BitwiseOperation.UnaryMinus(num);

    Assert.Equal<bool[]>(result, output);
}
```