WIP: Please understand that this page is still a work in progress.

There have been a lot of concerns about how the way cobertura handles things like switch, if, while, etc. statements. This wiki is designed to explain the branch coverage that cobertura uses on certain statements.
NOTE: These are subject to change and an update to this wiki page will be provided. Please understand that the jdk team could at any time alter the byte code so certain statements work more efficiently which could alter the code coverage percentages.

# If Statements
## Scenario 1 - Only one branch coverage
Example Source Code:
```java
if (x == 0) {
  System.out.println("X is zero");
} else {
  System.out.println("X is invalid");
}
```
* If the value of x is equal to 0, then this will be the branch coverage:
![](images/s11.png)

* If the value of x is not equal to 0, then this will be the branch coverage:
![](images/s12.png)


* If this code is executed two times, the initial value of x is equal to 0 and another value not equal to 0, then this will be the branch coverage:
![](images/s13.png)


So as you can tell, the only way to get "Complete" or "Full" code coverage with the if statement is to execute the if statement twice. Once for the if statement to be true and the other to be false.

## Senario 2 - Two if-else statements
```java
if (x == 0) {
  System.out.println("X is zero");
} else if (x == -1) {
  System.out.println("X is negative one");
} else {
  System.out.println("X is invalid");
}
```
* In the situtation above, let us say we pass in a value of 0 the first time and 1 the second time. This is the coverage:
![](images/s21.png)

As you can tell the middle if statement gets executed, however it has a read marker because the if statement never is -1.

## Scenario 3 - One line if statements
```java
if (x == 0) System.out.println("X is zero");
```
* Let us say you pass in a value of 1. This is the coverage:
![](images/s31.png)

## Scenario 4 - Special if statement [(Boolean) ? (true) : (false) ]
```java
boolean isZero = (x == 0) ? true : false;
```
* This is similar to how the single line if statement works in scenario 3. Let us say we pass in a value of 1. This is the coverage:
![](images/s31.png)

## Scenario 5 - Multiple Elements in If Statement (And Operator)
```java
if (x != 0 && y != 1) {
  System.out.println("X is not 0 and Y is not 1.");
} else {
  System.out.println("X is 0 and Y is 1.");
}
```

## Scenario 6 - Multiple Elements in if statement (Or Operator)
```java
if (x == 0 || x == 1) {
  System.out.println("X is either 0 or 1.");
} else {
  System.out.println("X is not either 0 or 1.");
}
```
# While and Do-While Statements
## Scenario 1
```java
int x = 0;
while(x != 5) {
  x++;
}
```
## Scenario 2
```java
int x = 0;
do{
  x++;
}while(x != 5);
```

# For-Loops
```java
for (int x = 0; x < 5; x++) {
  System.out.println(x);
}
```

# Foreach Loops
A for-each loop iterates though each element in a list. Let us say we have this example:
```java
List<String> x = new ArrayList<String>();
x.add("Hello");
x.add("World");
for(String element : x ) {
  System.out.println(element);
}
```
Info: The way this type of loop is pronounced is "For each String in x".