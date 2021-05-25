>## 1. file_select
* Library that outputs all of sub-files, starting with a specific directory.

Overview Implementations:
****

```python
#find all files and directories from specific directory

find_all_file(self, path, option) 
```

*Parameters*

     • path(string) 

     • option(int) – [ 0:all_type, 1:only_file, 2:only_dir ] 

*Return type*

       (list)

<hr>

```python
#find all files and directories from current directory

find_current_file(self, path, option)
```

*Parameters*

     • path(string)

     • option(int) – [ 0:all_type, 1:only_file, 2:only_dir ] 

*Return type*

       (int)

<hr>

```python
#find files from specific directories

find_by_filename(self, path, filename)
```

*Parameters*

     • path(string) 

     • filename(string)

*Return type*

       (list)

<hr>

```python
#find specific file type from a specific directory

find_by_type(self, path, filetype)
```

*Parameters*

     • path(string) 

     • filetype(string)

*Return type*

       (list)

<hr>


>## 2. file_arrange
* Remove comments from file


Overview Implementations:
****

```python
remove_comment(filepath, returnType, returnFilePath) 
```

*Parameters*

     • filepath(str) 

     • returnType(str) – [‘str’] TBD 

     • returnFilePath(str)


*Return type*

       (str)
