## Unit-test plan

###  Describe sum

- it should return 4 when adding 2 and 2
- it should return 0 when adding 5 and -5
- it should return 10.1 when adding 9 and 1.1

### Describe product

- it should return 10 when multiplying 2 and 5
- it should return 0 when multiplying 0 and 8
- it should return -4 when multiplying 2 and -2

### Describe min

- it should return 2 when numbers are 2 and 2
- it should return 0 when numbers are 0 and 6
- it should return -7 when numbers are -1 and -7

### Describe max

- it should return 2 when numbers are 2 and 2
- it should return 6 when numbers are 0 and 6
- it should return -1 when numbers are -1 and -7

### Describe head

- it should return null when the array is empty
- it should return 4 when the array is [4,a,'hey']
- it should return 'a' when the array is ['a',4,'hey']

### Describe tail

- it should return null when the array is empty
- it should return 3 when the array is [1, 2, 3]
- it should return 'hey' when the array is ['hey']

### Describe mid

- it should return [4,7] when the array is [3,4,7,2]
- it should return [4]  when the array is[3,4,7]
- it should return null when the array is empty

### Describe total

- it should return 0 when the array is empty
- it should return 6 when the array is [1,2,3]
- it should return 1 when the array is [1]

### Describe average

- it should return null when the array is empty
- it should return 8 when the array is [10,2,9,11]
- it should return 2.5 when the array is [3,2]

### Describe smallest

- it should return null when the array is empty
- it should return 3 when the array is [7,3,9]
- it should return -5 when the array is [-1,9,-5]

### Describe largest

- it should return null when the array is empty
- it should return 9 when the array is [7,3,9]
- it should return 0 when the array is [0,-5,-1]

### Describe merge

- it should return [2,8] when arrays are [2,8] and [] or [] and [2,8]
- it should return null when both the arrays are empty
- it should return [2,8,7,-3,1] when merging [2,7,1] and [8,-3]






