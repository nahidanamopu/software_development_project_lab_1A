# software_development_project_lab_1A


# Header 1
## Header 2
### Header 3


~~Deleted list~~

- List 1
- List 2

1. List 1
2. List 2



```java

public class FibonacciCalc {
  public static int fibRecursion(int count) {
    if (count == 0) {
      return 0;
    } // Oth fibonacci is 0

    if (count == 1 || count == 2) {
      return 1;
    } // 1st and 2nd Fibonacci are 1 and 1 only

    // calling function recursively for nth Fibonacci
    return fibRecursion(count - 1) + fibRecursion(count - 2);
  }

  public static void main(String args[]) {
    int fib_len = 9;

    System.out.print("Fibonacci Series of " + fib_len + " numbers is: \n");

    for (int i = 0; i < fib_len; i++) {
      System.out.print(fibRecursion(i) + " ");
    }
  }
}


```


Checkout my profile [link](https://google.com)



## Creating Table

| Header1 | Header2 |
|--------- | ------|
|row1 | row1|
|row2 | row2|

> This is my quote