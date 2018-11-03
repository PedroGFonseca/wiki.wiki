# Regex 

`^` - at the start of the string 

`$` - at the end of the string 

`.` - any character

`\S` - any character except white space 

`*` - repeated

`{9}` - repeated exactly 9 times 

`( )` return only this part 

`[abcd]` - a OR b OR c OR d

`[a-d]` - between `a` and `d`

`[3-7]` - between `3` and `7`  
 
`?` - lazy, gets the smallest possible string possible. 



## 
re.findall('"link":"(.+?)"', string)