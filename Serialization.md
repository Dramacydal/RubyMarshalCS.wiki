C# dump:
```C#
using RubyMarshalCS;
using RubyMarshalCS.Serialization.Attributes;

[RubyObject("Coord")]
class Coord
{
    public Coord()
    {
    }
    
    [RubyProperty("@lat")]
    public double Lat;

    [RubyProperty("@long")]
    public double Long;

    public Coord(double lat, double @long)
    {
        Lat = lat;
        Long = @long;
    }
}

[RubyObject("City")]
class City
{
    [RubyProperty("@name")]
    public string Name;
    
    [RubyProperty("@coords")]
    public Coord Coords;
}

class Program
{
    public static void Main(string[] args)
    {
        var city = new City()
        {
            Name = "Moscow",
            Coords = new Coord(55.751244, 37.618423)
        };

        RubyMarshal.Dump("city.bin", city);
    }
}
```

Ruby load:
```Ruby
class Coord
    attr_accessor :lat, :long
end

class City
    attr_accessor :name, :coords
end

obj = Marshal.load(File.binread('city.bin'))
```