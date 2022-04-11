[← Home](https://github.com/Gratt-5r2/UnionProject/wiki)

Union VDFS support content separation. You can specify for which engine the file/directory was created. For this in the end of the file/directory name use a `@` separator. After that you can list the target engines (separated by commas `,`):
- `G1` - Gothic 1
- `G1A` - Gothic Sequel
- `G2` - Gothic 2
- `G2A` - Gothic 2 NoTR

**Directory:**
```
System@G1
System@G2,G2A
```
**File:**
```
zMyPlugin.dll@G1,G1A
zMyPlugin.dll@G2,G2A
```

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Zipped-VDF-and-optimization) | [Next page →](0)