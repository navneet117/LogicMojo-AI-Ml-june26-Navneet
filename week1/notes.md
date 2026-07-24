Exercise 1

python
my_list = [10, 20, 30, 40, 50, 60, 70]
result = my_list[2:5]
print(result)   # [30, 40, 50]

Start index 2 included, stop index 5 excluded. Indices taken: 2, 3, 4.

Exercise 2

python
result = my_list[::-1]
print(result)   # [70, 60, 50, 40, 30, 20, 10]

Step -1 walks the list backward. Empty start/stop default to "last element" and "before first element" when the step is negative. This returns a new list; the original is unchanged. To reverse in place instead: my_list.reverse().

Exercise 3

python
my_list = [1, 2, 3, 4, 5, 6, 7, 8]
result = my_list[1:6:3]
print(result)   # [2, 5]

Start at index 1 (value 2), step by 3 → index 4 (value 5). Next candidate is index 7, which is ≥ stop 6, so it's excluded.
