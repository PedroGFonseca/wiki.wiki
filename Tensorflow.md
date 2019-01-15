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
with tf.Session() as sess:
    result = sess.run(c)
```

You can also run in `tf.eager`, with eager mode. This executes operations imperatively. This can be useful for development, but not for production. 

