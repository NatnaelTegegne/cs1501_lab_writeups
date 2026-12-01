# Nat205 Implementation

```
/**
 * @param {Array<Function>} functions
 * @return {Promise<any>}
 */
var promiseAll = function(functions) {
    return new Promise((resolve, reject) => {

        let result = [];
        let completed = 0;

        functions.forEach((fn, i) => {
            fn().then(
                value => {
                    result[i] = value;
                    completed++;

                    if(completed === functions.length){
                        resolve(result);
                    }
                },
                err => {
                    reject("Error");
                }
            );
        });
    });

};
```

# How my implementation works

The problem gives us an array of async functions and asks us to return a promise that resolves with an array of all their results in the same order as the functions, or rejects as soon as any one of them rejects, all without using the built in Promise.all. The key part is that the functions have to run in parallel, so we can't wait for one to finish before starting the next. To do this I return a new Promise and loop through the functions with forEach, calling each one right away so they all start at the same time. For each function I attach a .then, and when it resolves I store its value at result[i] instead of pushing it, because the functions can finish in any order and the results still need to match the original order. I also keep a completed counter, since I can't just check the length of result (setting result[2] before result[0] would already make the length 3). Once completed equals the number of functions, every promise has finished, so I resolve with the result array. If any function rejects, I reject the outer promise right away. A promise can only settle once, so any results or rejections that come in after that are just ignored.



