C# class or struct must be mapped to Ruby class with `RubyObjectAttribute`.
C# fields/properties must be mapped to Ruby with `RubyPropertyAttribute`

```C#
[RubyObject("Coord")]
class Coord
{
    [RubyProperty("@lat")]
    public double Lat;

    [RubyProperty("@long")]
    public double Long;
}

[RubyObject("City")]
class City
{
    [RubyProperty("@name")]
    public string Name;
    
    [RubyProperty("@coords")]
    public Coord Coords;
}
```
```Ruby
class Coord
    attr_accessor :lat, :long
end

class City
    attr_accessor :name, :coords
end
```
