When C# object does not have candidate for instance variable, it will be stored to field/property with `RubyExtensionDataAttribute`

Ruby object:
```Ruby
class SomeObject
    attr_accessor :a, :b, :c, :d, :e
end
```
C# load:
```C#
using RubyMarshalCS;
using RubyMarshalCS.Serialization;
using RubyMarshalCS.Serialization.Attributes;

public abstract class RubySerializationEntity
{
    [RubyExtensionData]
    public Dictionary<string, object?> _unknownFields = new();
}

[RubyObject("SomeObject")]
public class SomeObject : RubySerializationEntity
{
    [RubyProperty("@a")]
    public double A;

    [RubyProperty("@b")]
    public double B;

    [RubyProperty("@c")]
    public double C;
}

class Program
{
    public static void Main(string[] args)
    {
        var obj = RubyMarshal.Load<SomeObject>("some_object.bin");
        Console.WriteLine(obj.A);
        Console.WriteLine(obj.B);
        Console.WriteLine(obj.C);
        Console.WriteLine(obj._unknownFields["@d"]);
        Console.WriteLine(obj._unknownFields["@e"]);
    }
}
```