# Lab 10: Print FooBar Alternatively (LC #1115)
## Code Solution
```java
class FooBar {
    private int n;
    private Semaphore fooSem;
    private boolean go;
    private boolean gone;

    public FooBar(int n) {
        this.n = n;
        this.fooSem = new Semaphore(1, true);
        this.go = false;
        this.gone = false;
    }

    public void foo(Runnable printFoo) throws InterruptedException {
        fooSem.acquire();
        go = true;
        fooSem.release();
        while (!gone) {}
        for (int i = 0; i < n; i++) {
            fooSem.acquire();
        	// printFoo.run() outputs "foo". Do not change or remove this line.
        	printFoo.run();
            fooSem.release();
        }
    }

    public void bar(Runnable printBar) throws InterruptedException {
        while (!go) {}
        fooSem.acquire();
        gone = true;
        fooSem.release();
        for (int i = 0; i < n; i++) {
            fooSem.acquire();
            // printBar.run() outputs "bar". Do not change or remove this line.
        	printBar.run();
            fooSem.release();
        }
    }
}
```
## Code Explanation
I doubt that this is the best way to solve this problem, but here's how it works. We first initialize a Semaphore with `true` as its second argument to make it "fair" (FIFO). Then, I use two boolean variables `go` and `gone` to initialize the printing to make sure that "foo" prints first. Both `go` and `gone` are initialized to `false`. `foo()` first acquires the Semaphore, activates `go`, and then releases the Semaphore. Then `bar()`, which has been spinning in a while-loop waiting for `go` to be true, acquires the Semaphore, sets activates `gone` (starting `foo()`'s main loop), and then releases the Semaphore. This exchange guarantees that `foo()` will acquire the Semaphore in its main loop before `bar()` does, ensuring everything gets printed in the proper order.
Within the main loop, it's pretty simple. Each function waits its turn by acquiring the semaphore, calls its print function, and then releases the semaphore for the other function to use.
## Complexity Analysis
My time complexity is $O(n)$ because we're essentially running one complicated for-loop $n$ times. I don't really know how to prove this more definitively, because the time one cycle of the loop takes depends on how long one cycle of the other loop takes.
My space complexity is $O(1)$ because all I use is `go`, `gone`, and `fooSem`, all of which use constant space.