## Informal Hacking Documentation

This page is an informal collection of tips/tricks/nuggets designed to get the new, eager TenDRA developer up-to-speed quickly!

## Developer Orientation

The first place to start is the [Developer Orientation](http://www.tendra.org/developer-orientation) written by Katherine Flavel. 

## Tips

### Remaking Lexer/Parser After Changing SID/ACT Files

After changing any SID/ACT files in the front end, you will need to run the `regen` target in the `syntax` directory containing the modified SID/ACT file. For instance, if you modified the `syntax.sid` file for C, then you would need to run 

`bmake -r regen`

in the 

`tdfc2/src/c/syntax/`

directory. 