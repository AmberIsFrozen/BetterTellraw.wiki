# ID System
One of the core features of the mod is that it supports creating & referencing content using an id.  
Therefore you can change the content of the corresponding id, and all command referencing that id would also output the new content.
![image](https://user-images.githubusercontent.com/28094366/161475803-76f07070-3c86-4c1c-bbaa-23ad75a51ca5.png)

## Types
### Normal ID
A Normal ID is an unique identifier used for referencing your tellraw **within** a file.  

### Full ID
The Full ID is what you will usually see and reference in-game. The format is `<filename>.<Normal ID>`.  
For example, if you want to reference `test123` in `examples.json`, the Full ID would be `examples.test123`