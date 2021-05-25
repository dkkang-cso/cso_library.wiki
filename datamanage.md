### 1. data_num_convert
* Convert data to different types such as bin, int, hex, etc...
* Various data convert modules such as check numerical form and output of verilog/normal form.

Overview Implementations:
***

```python
data_convert(data ,target_type, form) 
```

*Parameters*

     • data(int or str) 

     • target_type(int) – [ 0:bin, 1:int, 2:hex ] default 2

     • form(int) – [ 0:verilog form, 1:normal ] default 0

*Return type*

       (str)

<hr>

```python
data_to_int(data, convert_mode)
```

*Parameters*

     • data(int) 

     • convert_mode – [ 0:bin, 1:int, 2:hex ] 

*Return type*

       (int)
<hr>

```python
int_to_data(self, data_type)
```

*Parameters*

     • data(int) 

     • convert_type – [ 0:bin, 1:int, 2:hex ] 

*Return type*

       (str)


