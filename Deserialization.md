Ruby dump:
```Ruby
class Coord
    attr_accessor :lat, :long
end

class City
    attr_accessor :name, :coords
end

moscow = City.new
moscow.name = "Moscow"
moscow.coords = Coord.new
moscow.coords.lat = 55.751244
moscow.coords.long = 37.618423

spb = City.new
spb.name = "Saint Petersburg"
spb.coords = Coord.new
spb.coords.lat = 59.9311
spb.coords.long = 30.3609

File.write('cities.bin', Marshal.dump([
    moscow, spb
]))
```
C# load:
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
        var cities = RubyMarshal.Load<List<City>>("cities.bin");
        foreach (var city in cities)
        {
            // ...
        }
    }
}
```