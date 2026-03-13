# Bubble-sort-and-selection-sort-
Practice program 
arr = [5, 2, 9, 1, 6]
print "Original List:", arr
for i in range(len(arr)):
    for j in range(0, len(arr)-i-1):
        if arr[j] > arr[j+1]:
            arr[j], arr[j+1] = arr[j+1], arr[j]
print "After Bubble Sort:", arr
arr2 = [5, 2, 9, 1, 6]
for i in range(len(arr2)):
    min_index = i
    for j in range(i+1, len(arr2)):
        if arr2[j] < arr2[min_index]:
            min_index = j
    arr2[i], arr2[min_index] = arr2[min_index], arr2[i]
print "After Selection Sort:", arr2
OUTPUT:

Original List: [5, 2, 9, 1, 6]
After Bubble Sort: [1, 2, 5, 6, 9]
After Selection Sort: [1, 2, 5, 6, 9]
