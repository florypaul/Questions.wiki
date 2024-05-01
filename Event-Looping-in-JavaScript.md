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