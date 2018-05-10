As stated in the previous section, the purpose of extracting features is to get information from an image. Basically, we are asking the image, does the kernel count depend on any information contained in the image?    For our purposes, we say that it depends on the number of front facing kernels and the avergae ratio of these kernels' widths to their heights.   

Having determined the front facing kernel count and average width to height ratio, we use them as variables that can be plugged into an equation that helps us predict the total kernel count. For example, we ask 'How many kernels do we have in total when there are 200 front kernels and an average width to height ration of 1.5?'. Our equation should be able to  predict the total count when these variables are plugged in. The equation will look like this:    
   
y = w1.x1 + w2.x2 + b   
   
where y is the total kernel count, x1 is the front facing kernel count and x2 is the average width to height ratio.   
   
The remaining 3 values w1, w2, and b are where machine learning comes in. With machine learning, we attempt to come up with numbers for these that given any x1(front count) and x2(w to h ratio), our equation returns a value that is equal to the total kernel count(if we had counted by hand).

To accomplish this, we employed a tool called Tensorflow which will be installed along with the requirements. With the aid of tensorflow, we employ a technique called Linear Regression to compute values for w1, w2, and b using precounted values to train our equation.

