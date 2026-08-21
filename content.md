The `is`{.python} operator checks whether two variables refer to the exact same object in memory.

# Same Object vs Same Value

```py-cell
list1 = [1, 2, 3]
list2 = list1 # list2 points to the same list object as list1
list3 = [1, 2, 3] # list3 is a different list object which happens to have the same contents

print("list1 is list2 (same object):")
print("  list1 is list2:", list1 is list2)
print("  list1:", hex(id(list1)))
print("  list2:", hex(id(list2)))

print("list1 is list3 (same contents, different object):")
print("  list1 is list3:", list1 is list3)
print("  list1:", hex(id(list1)))
print("  list3:", hex(id(list3)))
```
