Welcome to the MorphingDB wiki!

## udf list

### Model

#### create_model

create_model is used to import the libtorch model from the file system, with model_name for the model name, model_path for the path on the local file system, and model_description for the model description.

```sql
SELECT create_model(model_name, model_path, model_description);
```

#### modify_model

modify_model is used to update model path.

```sql
SELECT modify_model(model_name, model_path);
```

#### drop_model

drop_model is used to delete model in model_info.

```sql
SELECT drop_model(model_name);
```



#### predict_float

predict_float udf is used to use libtorch to deduce the output from the input column information called, which is a variadic column and return float.

```sql
SELECT predict_float(model_name, 'cpu'/'gpu', variable_input_column) from table;
```



#### predict_text

predict_float udf is used to use libtorch to deduce the output from the input column information called, which is a variadic column and return text.

```sql
SELECT predict_text(model_name, 'cpu'/'gpu', variable_input_column) from table;
```

#### predict_batch_float8

predict_batch_float8 use window function and the features of libtorch to aggregate the data,  window_size is based on you cpu or gpu.

```sql
SELECT predict_batch_floag8(model_name, 'cpu'/'gpu', variable_input_column) over (rows between current row and window_size following) FROM table;
```



#### predict_batch_text

predict_batch_float8 use window function and the features of libtorch to aggregate the data, return float, window_size is based on you cpu or gpu.

```sql
SELECT predict_batch_text(model_name, 'cpu'/'gpu', variable_input_column) over (rows between current row and window_size following) FROM table;
```



#### register_process

register_process is used to register the data preprocessing output processing function of the imported model. When create a new model, the user needs to write the pre and post processing function of the model and call register_process for registration.

```sql
SELECT register_process();
```



### Vector storage

Vector type in morphingdb is mvec, users can add mvec columns when creating tables.

```sql
create table vec_test(id integer, vec mvec);
```

#### store

User can insert vector data as a cstring from the sql command line, the cstring holds vector data information in [] and dimension information in {}. Of course, you can also not enter the dimension information. The dimension defaults to a 1* n-dimensional vector

```sql
insert into vec_test values(1, '[1.0,2.2,3.123,4.2]{2,2}');

insert into vec_test values(2, '[1.0,2.2,3.123,4.2]');
```

The vector with id 1 is 2*2 dimensional, and the vector with id 2 is 1*4 dimensional.

#### operator

Mvec supports addition, subtraction, and equality judgment.

```sql
-- add
update vec_test set vec=vec+vec;

-- sub
update vec_test set vec=vec-text_to_mvec('[1,2,3,4]');

-- equal
select * from vec_test where vec=='[1,2.2,3.123,4.2]';

```

#### transformation

MorphingDB supports conversion from arrays in float4, float8 integer text to mvec, and from mvec to arrays in float4.

```sql
insert into vec_test values(1, ARRAY[1.0,2.0,3.0,1.2345]::float4[]::mvec);

insert into vec_test values(1, ARRAY[1.0,2.0,3.0,1.2345]::float8[]::mvec);

insert into vec_test values(4, ARRAY[1.0,2.0,3.0,1.2345]::integer[]::mvec);

insert into vec_test values(3, '[1,2,3,4,5]'::text);

select vec::float4[] from vec_test;
```