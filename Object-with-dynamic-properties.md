Often instance variables can hold different types of object, e.g. float or int

They can be mapped to `DynamicProperty<int, double>` type

C# object with dynamic properties:
```C#
using RubyMarshalCS;
using RubyMarshalCS.Serialization;
using RubyMarshalCS.Serialization.Attributes;
using RubyMarshalCS.SpecialTypes;

[RubyObject("Feature")]
public class Feature
{
    [RubyProperty("@type")]
    public int Type;

    [RubyProperty("@param1")]
    public DynamicProperty<int, double> Param1;

    [RubyProperty("@param2")]
    public object Param2; // same as above  
}

[RubyObject("Item")]
class Item : RubySerializationEntity
{
    [RubyProperty("@id")]
    public int Id;
}

[RubyObject("Armor")]
class Armor : Item
{
}

[RubyObject("Weapon")]
class Weapon : Item
{
}

[RubyObject("Character")]
class Character
{
    [RubyProperty("@features")]
    public List<Feature> Features;
    
    [RubyProperty("@inventory")]
    public List<Item> Inventory;
}

class Program
{
    public static void Main(string[] args)
    {
        var obj = RubyMarshal.Load<Character>("character.bin");
        foreach (var feature in obj.Features)
        {
            var param1 = feature.Param1.Get();
            var param2 = feature.Param2;
        }
    }
}
```