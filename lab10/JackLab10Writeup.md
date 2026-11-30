## Lab 10: Print Foobar Alternately
### Code
```java
class FooBar {
    private int n;
    // private boolean lockBar;
    // private boolean lockFoo;
    private Semaphore lockFoo; 
    private Semaphore lockBar;

    public FooBar(int n) {
        this.n = n;
        this.lockFoo = new Semaphore(1, true); // start at 1 so it starts w foo
        this.lockBar = new Semaphore(0, true); // start at 0 so it waits its turn
    }

    public void foo(Runnable printFoo) throws InterruptedException {
        
        for (int i = 0; i < n; i++) {
            lockFoo.acquire(); // get it for foo   
        	// printFoo.run() outputs "foo". Do not change or remove this line.
            printFoo.run();
            lockBar.release(); // release for bar
        }
    }

    public void bar(Runnable printBar) throws InterruptedException {
        
        for (int i = 0; i < n; i++) {
            lockBar.acquire(); // vice versa
            // printBar.run() outputs "bar". Do not change or remove this line.
            printBar.run();
            lockFoo.release();
        }
    }
}
```

### Code Explanation
My code uses 2 semaphores, lockFoo and lockBar, to lock one thread while the other continues. 
lockFoo starts with a permit, and lockBar does not. lockFoo's permit lets foo print "foo", and 
then releases a permit for lockBar. A permit releasing for lockBar allows bar to aquire a permit,
which then prints "bar" and releases a permit for lockFoo. This process then continues n times.

### Time and Space Complexity
My time complexity is O(n) because O(1) work is done for n printings of foobar. My space
complexity is O(1) since I am only storing n and the 2 semaphores.
