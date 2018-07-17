An **EasyFutures** provides some functions to help you work with the sequences of Futures.

### fold:
You can convert a list of the values into a single value. Fold returns the Future with this value. Fold takes default value and then you perform action with default value and every value from the list.
``` swift
let futures = [Future<Int>(value: 1), Future<Int>(value: 2), Future<Int>(value: 3)]

futures.fold(0) { defaultValue, currentValue -> Int in
    return defaultValue + currentValue
}.onSuccess { value in
    print(value) // 6
}
``` 
Can catch errors.
``` swift
let error = NSError(domain: "", code: -1, userInfo: nil)

futures.fold(0) { defaultValue, currentValue -> Int in
    throw error
}.onError { error in
    print(error) // error
}
``` 
### traverse:
Traverse can work with any sequence. Takes closure where you transform the value into the Future. Returns the Future which contains array of the values from the Futures returned by the closure.
``` swift
[1, 2, 3].traverse { number -> Future<String> in
    return Future<String>(value: "\(number * 100)")
}.onSuccess { value in
     print(value) // ["100", "200", "300"]
}
```
### sequence:
Transforms a list of the Futures into the single Future with an array of values.
``` swift
let futures = [Future<Int>(value: 1), Future<Int>(value: 2), Future<Int>(value: 3)] // [Future<Int>, Future<Int>, Future<Int>]
let sequence = futures.sequence() // Future<[Int]>
sequence.onSuccess { numbers in
    print(numbers) // [1, 2, 3]
}
``` 