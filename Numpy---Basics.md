# Numpy arrays
```py
a = np.array([1, 2, 3, 4, 5, 6]) # One-dimension
a = np.array([ [1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12] ]) # Multi-dimension (note double level of brackets)
```
Dimension in numpy are called axes. On peut Copier la `shape` d'un tenseur avec la méthode 
```py
B = np.empty_like(A) # B.shape = A.shape
```

## Links
* [Numpy Official Documentations](https://numpy.org/doc/stable/index.html)
* [Numpy Absolute Beginner Documentation](https://numpy.org/doc/stable/user/absolute_beginners.html)