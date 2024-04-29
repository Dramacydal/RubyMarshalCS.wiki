Custom structures can be converted during deserealization

For structure a converter should be registered with `CustomConverterAttribute`

Ruby dump:
```Ruby
obj = [
    [
        1714349872,
        "script #1",
        Zlib::Deflate.deflate("some code for script #1", Zlib::BEST_COMPRESSION)
    ],
    [
        1714349896,
        "script #2",
        Zlib::Deflate.deflate("some code for script #2", Zlib::BEST_COMPRESSION)
    ],
    [
        1714349958,
        "script #3",
        Zlib::Deflate.deflate("some code for script #3", Zlib::BEST_COMPRESSION)
    ]
]

File.write("scripts.bin",
    Marshal.dump(obj)
)
```
C# load:
```C#
using System.Numerics;
using System.Text;
using RubyMarshalCS;
using RubyMarshalCS.Conversion;
using RubyMarshalCS.Conversion.Attributes;
using RubyMarshalCS.Serialization;
using RubyMarshalCS.SpecialTypes;

class Program
{
    [CustomConverter]
    class ScriptConverter : AbstractCustomConverter<List<object>, Script>
    {
        protected override void ConvertForward(List<object> from, out Script to)
        {
            to = new()
            {
                Stamp = (int)(BigInteger)from[0],
                Name = (SpecialString)from[1],
                Code = Encoding.UTF8.GetString(RubyDeflate.Inflate(((SpecialString)from[2]).Bytes)),
            };
        }
        
        protected override void ConvertBack(Script from, out List<object> to)
        {
            to = new();
            to.AddRange(new List<object>()
            {
                new BigInteger(from.Stamp),
                from.Name,
                new SpecialString(RubyDeflate.Deflate(Encoding.UTF8.GetBytes(from.Code)), Encoding.UTF8)
            });
        }
    }

    class Script
    {
        public int Stamp { get; set; }
        public string Name { get; set; }
        public string Code { get; set; }
    }

    public static void Main(string[] args)
    {
        var data = RubyMarshal.Load<List<Script>>("scripts.bin");
    }
}

```