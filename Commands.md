# Commands
`/btellraw` - Root Command. (Permission: `btw`)  
`/btellraw reload` - Reload all tellraws. (Permission: `btw.reload`)  
`/btellraw send` - Send a tellraw. (Permission: `btw.send`)  
`/btellraw add` - Add a tellraw. (Permission: `btw.add`)  

## Adding a tellraw
`/btellraw add <filename> <Normal ID> <Raw JSON Text/String>`  

## Sending a tellraw
Send tellraw to player targeted with selector: `/btellraw send entity @a <Raw JSON Text/Full ID/String> <Placeholders>`  
Send tellraw to player between 2 positions: `/btellraw send pos x1 y1 z1 x2 y2 z2 <Raw JSON Text/Full ID/String> <Placeholders>`  
**Note: Using non-ASCII character or Spaces in ID requires you to put a quote around it "like this"**

## Placeholders
You may use Java Formatting Syntax in your tellraws.  
The syntax for the **Placeholders** argument is "placeholder1,placeholder2,placeholder3..."