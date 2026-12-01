# My Solution
```javascript
/**
 * @param {Array<Function>} functions
 * @return {Promise<any>}
 */
var promiseAll = function(functions) {
    return new Promise((resolve, reject)=>{
        const promises=[]
        let err=false
        let count = 0;
        for (let i = 0;i<functions.length;i++){
            functions[i]()
                .then(result=>{
                    if (!err){
                        promises[i]=result
                        count++
                        if (count===functions.length){
                            resolve(promises)
                        }
                    }
                })
                .catch(error=>{
                    if (!err){
                        err=true
                        reject(error)
                    }
                })

        }
    })
    //vals=[]
    //const p = functions[0]().then((val)=>{vals.push(val)
    //return vals})
    //return p
};
```

# Why it works
I start by returning a promise, which itself is constructed with a hidden function that is the entirety of my code. When I previously had it create the promise as a constant, and then subsequently return it, I failed a single test case. I am not sure
why this is. The anonymous function creates an array of promises that will resolve before the wrapper promise does. I iterate through the functions, calling each and putting the result in it's respective place in the promise array. By making use of the
`then` function on promises, I ensure that each one is running in parallel. When any function rejects with an error, I abandon all promises and reject with the error. Also in my code I have a comment block at the end which shows how this would work
with  just one promise, so that the comparison can be made in the implementation.
# Runtime
Because the code is running in parallel, it should take as long to execute as the longest function in the input in the worst case. I suppose this would be called `O(1)`, because the runtime does not scale based on the size of the input.
# Space
This implementation would be `O(n)` because I create an array of the size of the amount of input functions.
