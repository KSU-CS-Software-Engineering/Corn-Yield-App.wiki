The testing suite used for this project is unittest, a standard library testing module. If you don't have experience with this testing framework, I recommend reading the [official documentation](https://docs.python.org/2/library/unittest.html) on unittest.

The only test that currently exists is `test_final_count.py`. This test compares the experimental final kernel count gained from the machine learning model against the official kernel counts of each corn from ```total_kernel_counts.csv```. This requires the ```tests/images``` folder to be filled with only corn IDs that exist in ```total_kernel_counts.csv```. 

The test can be ran from the ```tests/``` directory as so:
```
$ python3 test_final_count.py
```
A file named ```test_final_count.csv``` will be created afterwards containing the test results.