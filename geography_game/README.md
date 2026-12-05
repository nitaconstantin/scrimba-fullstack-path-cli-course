Commands:
Find: 
find . -name 'forest*'
find . -type d -iname 'forest*' 
find .. -type f -iname 'large*' 
Kill:
CTRL + C stops your process
Rename, Move and Copy:
Rename: mv [old_name] [new_name]
Move: mv [file] [new_location]
Copy for files: cp [original_name] [copy_name]
Copy for directories: cp -r [original_name] [copy_name] 
Search in files: grep [string] [file]
Search in files with options: grep -n ',' [file]
Replace content in files: sed 's/,/:/' team*
Count values: wc [filename]
Sort file contents: sort [filename]
