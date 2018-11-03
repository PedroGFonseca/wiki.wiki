# Regex 

## Basics 

`^` - at the start of the string 

`$` - at the end of the string 

`.` - any character

`\S` - any character except white space 

`*` - repeated (can be 0 instances)

`+` - repeated, but at least one instance 

`{9}` - repeated exactly 9 times 

`( )` return only this part 

`[abcd]` - a OR b OR c OR d

`[a-d]` - between `a` and `d`

`[3-7]` - between `3` and `7`  
 
`?` - lazy, gets the smallest possible string possible. 

## A few examples 

`\[(\S+)\]` - return the bit that's in parenthesis, as long as it isn't just whitespace or empty 

## Methods 

Return the match:
`re.findall(expression, string)`

Return True if there is a match:
`re.search(expression, string)`