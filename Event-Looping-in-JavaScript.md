In JavaScript, **event looping** is a crucial concept, particularly in asynchronous programming. The event loop is what allows JavaScript to perform non-blocking operations, meaning it can execute multiple tasks concurrently without waiting for each one to finish before moving on to the next. Here's how it works:

![image](https://github.com/florypaul/Questions/assets/101526610/3f4caf25-739d-4b78-a203-b22b6e930e50)

In the above example the output will be 
1. End 
2. Asynchronous operation completed 

In this example, **setTimeout is an asynchronous function** that waits for a certain amount of time before executing the provided callback function. While JavaScript waits for those two seconds, it doesn't freeze. Instead, it **continues executing any synchronous code**.

![image](https://github.com/florypaul/Questions/assets/101526610/b80ef6f9-bb0e-4bc1-a203-af8517e87be8)
In this case, the "event listener added" will output first. When the user clicks the button, only then event is added to the event queue. So only on click of the button "Button clicked" will be the output

Another example:
  console.log("zero")
    setTimeout(() => {
      console.log("one")
    }, 200)
    setTimeout(() => {
      console.log("two")
    })
    const promise1 = new Promise((resolve, reject) => {
      setTimeout(resolve, 500, "three");
    });
    console.log("four")
    const promise2 = new Promise((resolve, reject) => {
      setTimeout(resolve, 100, "five");
    });
    Promise.race([promise1, promise2]).then((value) => {
      console.log(value);
    });
    Promise.race([promise1, promise2]).then((value) => {
      console.log(value);
    });

output will be - 
zero
four
two
five
three

Here's the breakdown:

1. console.log("zero"): Prints "zero" to the console.
2. setTimeout(() => { console.log("one") }, 200): Schedules a timeout to print "one" after 200 milliseconds.
3. setTimeout(() => { console.log("two") }): Schedules a timeout to print "two". Since no delay is provided, it defaults to 0 milliseconds, but it gets pushed after the other setTimeout with 200 milliseconds delay.
4. const promise1 = new Promise((resolve, reject) => { setTimeout(resolve, 500, "three"); });: Creates a promise promise1 which resolves to "three" after 500 milliseconds.
5. console.log("four"): Prints "four" to the console.
6. const promise2 = new Promise((resolve, reject) => { setTimeout(resolve, 100, "five"); });: Creates a promise promise2 which resolves to "five" after 100 milliseconds.
7. Promise.race([promise1, promise2]).then((value) => { console.log(value); });: Executes the race between promise1 and promise2. Since promise2 resolves faster, "five" is printed.
8. Promise.race([promise1, promise2]).then((value) => { console.log(value); });: Again, executes the race between promise1 and promise2. Since promise2 already resolved, "five" is printed again.

_So, the output follows the order: "zero" -> "four" -> "two" -> "five" -> "three"._

***


Output of the below code:
1. console.log("20" + 1): This statement concatenates the string "20" with the number 1. Since one of the operands is a string, JavaScript converts the number to a string and performs concatenation. So, the output will be "201".

2. console.log(1 + "1" + 2 + 4): Here, we have a series of additions. JavaScript starts with the number 1, then encounters a string "1", so it coerces the number into a string and concatenates, resulting in "11". Then it continues concatenating with the number 2, resulting in "112". Finally, it adds the number 4. So, the output will be "1124".

3. if (console.log("20")) { console.log("hello") }: This line will first log "20" to the console and return undefined (the return value of console.log). Since undefined is a falsy value, the if condition evaluates to false, and "hello" will not be printed.

4. console.log(1 + 2 + 3 + "20" + 1 + 2 + 1): This expression starts with arithmetic addition: 1 + 2 + 3 equals 6. Then it encounters a string "20", so it concatenates "6" with "20", resulting in "620". The subsequent additions (1 + 2 + 1) are straightforward arithmetic, resulting in 4. So, the final output will be "6204121".