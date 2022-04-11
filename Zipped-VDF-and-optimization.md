[← Home](https://github.com/Gratt-5r2/UnionProject/wiki)

# Compression
Union supports compression in `.vdf` volumes based on zip algorithm. Special [zipped-stream](https://github.com/Gratt-5r2/ZippedStream) allows to read data very quickly.

If you have a big volume, you can try to compress it (for example zGamePad.vdf 30MB compressed to 2.5MB due of textures). This allows you to reduce the occupied disk space on the player's disk. Steam Workshop will copy your files faster and also wear out the player's disk less.

You can compress or decompress volume with this [VDFS tool](https://drive.google.com/file/d/1NdcjJVoGN8XsPd2take6HIrXeIPQnk9H/view?usp=sharing). To adjust the compression ratio and read speed, open **File** → **Zip options**.

![image](https://user-images.githubusercontent.com/55413597/162809908-921b8073-8065-439b-9c67-42168f043222.png)

Compression rule:
- Less zipped block = Less compression ratio, Higher speed.
- Higher zipped block = Higher compression ratio, Less speed.

For a normal situation, the block ⅛ MB is optimal.

# Optimization
If you use many files with the same contents, you can use the VDFS optimization tool. After that, all volume files will refer to the once data source.

![image](https://user-images.githubusercontent.com/55413597/162811774-d445eb5e-9d65-40f0-bcf9-b9b43e4b57c9.png)

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/VDFS-and-data-reading-priority) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Content-separation-by-Engine)
