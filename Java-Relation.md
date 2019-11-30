# Managing Java Objects
## Using Java Object
### Example Usage
```javascript
Packages.java.io.File;
Packages.java.io.FileInputStream;
var fis = new FileInputStream(new File("C:/hello.txt"));
```
## Reflections
All java objects imported to this plugin will actually imported as reflection<br>
so, you can get any private fields or call any private methods without using Java Reflection.<br>