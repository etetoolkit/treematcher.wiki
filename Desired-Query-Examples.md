### Example 1
Trees where a subtree is found that: 1) has a duplication node 2) which involves tips containing A and B, but not C 3) and that might contain 1 or more additional duplications in A but not in C. For instance this would match:
```
print Tree('((( ((A, A), B), (A,B) ), (A, B)), ((C, D), (C,D)));')

               /-A
            /-|
         /-|   \-A
        |  |
      /-|   \-B
     |  |
     |  |   /-A
   /*|   \-|
  |  |      \-B
  |  |
  |  |   /-A
  |   \-|
--|      \-B
  |
  |      /-C
  |   /-|
  |  |   \-D
   \-|
     |   /-C
      \-|
         \-D
```
as well as two matches here (Star symbol):
```
print Tree('(((( ((A, A), B), (A,B)), (A,B)), (A, B)), ((C, D), (C,D)));')

                  /-A
               /-|
            /-|   \-A
           |  |
         /-|   \-B
        |  |
        |  |   /-A
      /*|   \-|
     |  |      \-B
     |  |
     |  |   /-A
   /*|   \-|
  |  |      \-B
  |  |
  |  |   /-A
  |   \-|
--|      \-B
  |
  |      /-C
  |   /-|
  |  |   \-D
   \-|
     |   /-C
      \-|
         \-D```


but not
```print Tree('(((( ((A, A), C), (A,B)), (A,B)), (A, B)), ((C, D), (C,D)));')

                  /-A
               /-|
            /-|   \-A
           |  |
         /-|   \-C
        |  |
        |  |   /-A
      /-|   \-|
     |  |      \-B
     |  |
     |  |   /-A
   /-|   \-|
  |  |      \-B
  |  |
  |  |   /-A
  |   \-|
--|      \-B
  |
  |      /-C
  |   /-|
  |  |   \-D
   \-|
     |   /-C
      \-|
         \-D```