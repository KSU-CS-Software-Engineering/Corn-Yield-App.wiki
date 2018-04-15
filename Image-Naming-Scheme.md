All corn images used for training purposes will follow this naming scheme: cornID_batchNumber.file_ext.
```
e.g. 1_batch2.jpg, 2_batch4.jpg, 5_batch1.jpg.
```

cornID identifies the specific corn in question by a positive integer. A list of these cornIDs and their kernel counts can be found in ```csv/total_kernel_counts.csv```. 

batchNumber specifies which batch of photos (the agriculture department gives you a set of corn images at a time)  the cornID was used in as any individual corn can be utilized many times. However, using batchNumber isn't set in stone. It was primarily added so multiple images using the same cornID can exist in the same directory. If a situation arises where a batchNumber doesn't exist, any unique string of characters can be used.

