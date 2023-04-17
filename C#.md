# Content

- [Value & Reference Types](https://www.tutorialsteacher.com/csharp/csharp-value-type-and-reference-type)
   - [String](https://www.tutorialsteacher.com/csharp/csharp-string) is a reference type, but it is immutable. It means once we assigned a value, it cannot be changed. If we change a string value, then the compiler creates a new string object in the memory and point a variable to the new memory location.
   - All the **value types** derive from **System.ValueType**, which in-turn, derives from **System.Object**.
      - **System.Object**
         - **System.ValueType**
            - Value types (bool, byte, char, etc...)