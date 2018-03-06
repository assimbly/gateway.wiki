The file component pick up files from a directory or saves files to a directory.

## URI

Name of the directory

## URI Examples

`C:\Dir1`

or

`/Home/User/Dir1`
         
You can just take the path of the directory and not have to bother about OS.

## Common options

* filterFile (filter)
	
Filters the file based on Simple language. For example to filter on file size, you can use $file:size 5000	

* move (filter)
	
Expression (such as Simple Language) used to dynamically set the filename when moving it after processing. To move files into a .done subdirectory just enter .done.

* charset (common)
	
This option is used to specify the encoding of the file.

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/camel-core/src/main/docs/file-component.adoc)
