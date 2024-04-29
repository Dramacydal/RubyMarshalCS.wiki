Object with user-defined marshalling must be marked by `RubyUserSerializerAttribute`

C# dump:
```C#
using RubyMarshalCS;
using RubyMarshalCS.Serialization;
using RubyMarshalCS.Serialization.Attributes;

[RubyObject("Color")]
[RubyUserSerializer(typeof(ColorSerializer))]
public class Color
{
    [RubyProperty("@red")]
    public double Red;
    [RubyProperty("@green")]
    public double Green;
    [RubyProperty("@blue")]
    public double Blue;
    [RubyProperty("@alpha")]
    public double Alpha;
}

class ColorSerializer : AbstractRubyUserSerializer<Color>
{
    public override void Read(Color obj, BinaryReader reader)
    {
        obj.Red = reader.ReadDouble();
        obj.Green = reader.ReadDouble();
        obj.Blue = reader.ReadDouble();
        obj.Alpha = reader.ReadDouble();
    }

    public override void Write(Color obj, BinaryWriter writer)
    {
        writer.Write(obj.Red);
        writer.Write(obj.Green);
        writer.Write(obj.Blue);
        writer.Write(obj.Alpha);
    }
}

[RubyObject("Pixel")]
class Pixel
{
    [RubyProperty("@x")]
    public int X;
    [RubyProperty("@y")]
    public int Y;
    [RubyProperty("@color")]
    public Color Color;
}

class Program
{
    public static void Main(string[] args)
    {
        List<Pixel> pixels = new()
        {
            new() { X = 0, Y = 0, Color = new Color() { Red = 255.0, Green = 0.0, Blue = 0.0, Alpha = 255.0 } },
            new() { X = 100, Y = 200, Color = new Color() { Red = 0.0, Green = 255.0, Blue = 0.0, Alpha = 127.0 } },
        };

        RubyMarshal.Dump("pixels.bin", pixels);
    }
}
```
Ruby load:
```Ruby
class Color
  attr_accessor :red, :green, :blue, :alpha
  def initialize(data)
    @red, @green, @blue, @alpha = *data
  end
  def _dump(limit)
    [@red, @green, @blue, @alpha].pack("EEEE")
  end
  def self._load(obj)
    Color.new(obj.unpack("EEEE"))
  end
end

class Pixel
    attr_accessor :x, :y, :color
end

obj = Marshal.load(File.binread('pixels.bin'))

```