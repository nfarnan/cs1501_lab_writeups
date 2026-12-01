# Lab 10 writeup
## Alexander Mitasev (ajm674)

**Full code solution:**
```
/**
 * @param {Array<Function>} functions
 * @return {Promise<any>}
 */
var promiseAll = function(functions) {
    if (functions.length === 0){
        return Promise.resolve([]);
    }
    const outputs = new Array(functions.length);
    let resolveCounter = 0;

    return new Promise((resolve, reject) => {
        functions.forEach((fn, index) => {
            fn().then((value) => {
                outputs[index] = value;
                resolveCounter += 1;

                if(resolveCounter === functions.length){
                    resolve(outputs);
                }
            }).catch((err) => {
                reject(err);
            });
        });
    });
};

```
**What the code is doing and why:**\
This program iterates through an array of functions, then creates a new promise for each function, executing each function in parallel, then placing the return values in an array that is returned. If an error happens in the function, the function is rejected and that is placed in the final array
**Runtime and Memory Analysis:**\
There is not a significant runtime overhead, since the functions are in parallel, so the final runtime is bounded by which function takes the longest to execute. We use O(n) extra space due to the creation of a new array.