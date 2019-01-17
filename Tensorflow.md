### What is tensorflow?

- Numerical computation platform that uses directed acyclic graphs (DAG)  
    - Not just ML  

- Tensor: n dimensional array of data 

- Why directed acyclic graphs? 
    - Portability! 
    - Language independent representation of the code 
    - Things get written in python, but run differently depending on the platform and OS  
    - That's why we can run predictions on an offline chip or phone. 
    - This model may be updated locally on a phone (weight update on small devices) 
    - Event allows for federated learning (aggregating multiple users updates)
 
### API hierarchy 
You will probably live in the top two layers (and maybe Keras has made this chart obsolete) 
![](https://i.pinimg.com/originals/2b/a8/bf/2ba8bfd9ba021bdc1c083146db6350e0.png)

- Cloud Machine Learning Engine is hosted Tensorflow. 

## Programming in Tensorflow 
- Lazy evaluation (to make the switch from Python to c++ easier)

First you build the DAG 
```
a = ft.constant([5, 3, 8])
b = tf.constant([3, -1, 2])
c = tf.add(a, b)
```
Then you run it 
```
with tf.Session() as sess:  # this ensures the session is closed when we are done 
    result = sess.run(c)
```

You can also run in `tf.eager`, with eager mode. This executes operations imperatively. This can be useful for development, but not for production. 

`z.eval()` is a shortcut, and is used instead of `sess.run()`

For the most frequent operations you can just use (for instance) `a + b` instead of tf.add(a, b)

### tf.eager 
For debugging / development eager mode is useful 

To switch modes, run `tfe.enable_eager_execution()`

### Visualising a graph 

Create the output graph with (example) 
```
with tf.Session() as sess:
    with tf.summary.FileWriter('summaries', sess.graph) as writer:
        a1, a3 = sess.run([z1, z3])
```
- You can then visualise this graph with Tensorboard (optionally you can put it on Google Cloud storage) 
- Can be launched from 
    - datalab 
    - cloudshell 

### Tensor and Variable 

##### Tensor
You can create tensors by stacking constants, for instance 
```
x1 = tf.constant([2, 3, 4])
x2 = tf.stack([x1, x1])
x3 = tf.stack([x2, x2, x2,x2])
```

You can also slice tensors to get "sub-tensors": 
```
x = tf.constant([[3, 5, 7], 
                  4, 6, 8])
y = x[:, 1]
```

##### Variable
- Variables can change value during the computation 
  - They are created with the `get_variable` within a `variable scope`
  - They are generally initialised with a truncated `normal_normal_initialiser`, and `trainable=True` (some exceptions to trainable=True, such as transfer learning) 
- They are initialised with `global_variables_initialiser().run()`

![](https://i.imgur.com/CwmLDNt.png)

- Placeholders are the equivalent of inputs to functions, to avoid hardcoding amounts. 
```
a = tf.placeholder('float', None)
...
with tf.Session() as session:
    session.run(b, feed_dict={a: [1, 2, 3]})
```

## Tensorflow Python API 

#### Debugging 
- Try to isolate the method in question 

#### Approach to most common error messages 
- Try to fake the input data by hard-coding some input in another interpreter 
- add a bunch of print statements 

#### Shape problems 
- Batches often send incomplete data in the last batch, leading to shape sizes, which no longer match the batch size. That's when you get something like `(?, 3)`

- Shape coercing is done with `tf.reshape`, `tf.expand_dims`, `tf.slice`, `tf.squeeze`

> `reshape()` is the only one you actually need, `expand_dims` and `squeeze` are just cases of these.  
> `tf.expand_dims(n)` --> changes the dimentions of the tensor to n
> `tf.squeeze()` --> removes dimensions 
> `tf.slice(x, start_position, [dim1, dim2, ...])` --> long form way of slicing 

#### Datatype errors 
- You can't add floating point arrays to integer arrays. It doesn't "know" if you want to round to inter, or turn everything into float. 
- to solve this, you use `tf.cast`

#### Debugging full programs 

- Sometimes errors just happen under certain circumstances (e.g. at a particular batch)

Tools: 
- `tf.print`
  - Can be used to log specific tensor values. 
- Prints the actual value, avoiding the lazy execution issue
- Example: 
```
print_ab = tf.Print(s, [a,b])
s = tf.where(tf.is_nan(s), print_ab, s)
```

> - `tfdbg` --> debug! 
> - tensorboard --> also very useful for debugging

Changing the log verbosity can sometimes help with debugging 
- `tf.logging.set_verbosity(tf.logging.INFO)`

