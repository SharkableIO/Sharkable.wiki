add using
```csharp
using Sharkable
```

first add extension
```csharp
builder.Services.AddShark();
```

for aot users please specify assemblies by youself and avoid code trim
```csharp
build.Services.AddShark([typeof(Program).Assembly]);
```

add use extension
```csharp
var app = builder.Build();

//add this line
app.UseShark();
```

there you go, enjoy the freedom of Sharkable!