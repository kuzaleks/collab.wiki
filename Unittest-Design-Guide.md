For the sake of simplicity, let's use array sorting function for demonstration.

## Typical Cases

Start by testing the most trivial cases. It would be a good initial point for the further progress. It also shows whether we need proceed with testing or not.

The example for the sorting function is the array of size less or equal to 100 with integer or float values of reasonable sizes.

## Set of Less Trivial Cases

In this part we try to cover as many typical cases as we can. Very both the sizes and the content of the input data.

Example:

* array of size more than 1e4;
* array sorted in ascending/descending order;
* array array with values that might very in large range: from 1e-12 to 1e8;
* array that contains positives, negatives and zeros;
* etc.

## Extreme Cases

Here we try to test the behavior of the function the most tough input parameters.

Example:

* array with extreme sizes;
* array with elements of extreme values;

## Performance (Non-Functional testing)

In this section the goal is to cover such function features as memory consumption and performance (execution time)

Example:

* time that the function takes to sort array of some specific size;
* memory that is consumed for some input;
* the dependency of time and memory consumption over the input size (It can be compared with theoretical complexity)
