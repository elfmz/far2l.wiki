Synopsis: <br>
`; comment` <br>
`[Section]` <br>
`KeyName=string value` <br>
`# another comment` <br>
`[Section/Subsection]` <br>
`IntKeyName=123` <br>
`HexIntKeyName=0xabc` <br>
`HexBytesKeyName=1a2b3c4d` <br>
`SpacedHexBytesKeyName=1a 2b 3c 4d` <br>
`"Escaped\EKey\tName"="Escaped\EString\tValue"` <br>

When content is parsed all spaces at beginnings and end of lines trimmed

Lines that starts by # or ; just ignored, thus can be used as comments

Escaping applied only in case where it is required:
* For section names: escaping required in case actual section name starts and ends by double quotes (") or contains characters with {'\n' (line feed), '\r' (carriage return), '\x00' (NUL char)}
* For key names: escaping required in case actual key name starts and ends by quote (") or starts by any of following characters: {';', '#', '[', ' ', '\t'} or ends by any of characters: {' ', '\t'} or contains any of {'=', '\n', '\r', \x00'}
* For value names: escaping required in case actual value starts and ends by quote (") or starts by any of following characters: {';', '#', '[', ' ', '\t'} or ends by any of characters: {' ', '\t'} or contains any of {'=', '\n', '\r', \x00'} 

Escaping implemented by appliing following string transformations:
* Adding double quote at beginning and ending of string.
* Following character codes are replaced by following sequenced (in C-notation):<br>
   '\r' -> "\\r"<br>
   '\n' -> "\\n"<br>
   '\t' -> "\\t"<br>
   '\x00' -> "\\0"<br>
   '\\' -> "\\\\"<br>
   '=' -> "\\E"}<br>
* When parsing file un-escaping performed only if raw string representation starts and ends by double quotes. Other strings taken as is. In case of meeting unrecognized escape sequence in quote-enclosed raw string parser treats such sequence also as is, but complains about it into stderr.
