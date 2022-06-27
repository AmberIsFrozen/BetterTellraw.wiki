This mod supports using [Placeholder API](https://placeholders.pb4.eu) to display dynamic content about the server.  
# Placeholders
You can think of placeholders as like a tag, where that tag would be replaced with another value when sending it.  
For example a **Server's TPS**, **World Time**, **Number of online player** etc.  
These are all difficult/annoying to implement into Minecraft's JSON Text Component, but otherwise very easy thanks to Placeholder API.
## Examples
### Output the TPS and MC Version
Input: `/btellraw send entity @s "The current TPS is %server:tps%, we're running on %server:version%"`  
Output: `The current TPS is 20.0, we're running on 1.17.1`

### Output the current time of the world
Input: `/btellraw send entity @s "The current time of this world is %world:time%"`  
Output: `The current time of this world is 20:05`

To learn more, you can check out the [Default Placeholder List here](https://placeholders.pb4.eu/user/default-placeholders/).  
You may incorporate these tags to your own tellraw. 
The only context that is parsed is `Server` and `World`.

## Simplified Text Format
As title, this is a simplified way of writing a formatted Minecraft message, without having to manually write those Raw JSON Text.  
To learn more about the syntax, [Click Here](https://placeholders.pb4.eu/user/text-format/)

### Examples
Input: `/btellraw send entity @s "<red>This is some <underline>TEXT</underline></red>"`  
Output:  
![image](https://user-images.githubusercontent.com/28094366/175879886-e578c5c9-7f4b-448e-83df-a6d7e70de31a.png)
