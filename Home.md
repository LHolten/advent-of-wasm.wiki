# This is a small website for competitive programming!

All submissions have to be compiled to webassembly.
Webassembly was chosen for its sandboxed execution and because it can be compiled from many languages.
Sandboxed execution is essential to check correctness on the server and to rank solutions.

Note that if you want to seriously compete, your choice of language matters a lot.
At the moment, the only viable languages seems to be webassembly text format (wat).

Try it here: https://wasm.lucasholten.com/problem

# Useful tools
- https://wasdk.github.io/wasmcodeexplorer/ is a very nice wasm file viewer. It allows you to quickly see which parts of the file are using your precious bytes.
- https://pengowray.github.io/wasm-ops/ is an overview of all the instructions available in webassembly. It is useful to discover new instructions and documents their behaviour.
- https://github.com/WebAssembly/wabt is a toolkit for working with wasm files. One of its uses is translating wat2wasm and wasm2wat. These conversions can also be done in the browser at https://webassembly.github.io/wabt/demo/

# "decimal" problem statement:
An ascii decimal number is written into linear memory `memory` at location `string_base`.
Your function `solve` is called with the number of characters that the number is long.
You need to decode the number that was encoded in the string.
The output of your function should be a 64 bit unsigned number.
You can assume that the input will always fit in a 64 bit unsigned number.

You need exports
- `string_base`: i32 
- `memory`
- `solve`: i32 -> i64

# "decimal_fmt" problem statement:
Your function `solve` is called with a 64 bit unsigned number.
Your job is to write this number as decimal into linear memory `memory` at any location.
`solve` should return the length of the decimal number and set the global `string_base` to its location.
Note that the minimum length of the decimal number should be 1 (even when the input is 0).

You need exports
- `string_base`: i32 
- `memory`
- `solve`: i64 -> i32

# Wat example:
```wat
(module
  ;; create a new memory and export it, set the minimum size to 1 page (64KiB)
  (memory (export "memory") 1)
  ;; create a new global and export it, set the initial value to 4
  (global $base (export "string_base") i32 (i32.const 4))
  ;; create a new function and export it
  (func (export "read") (param $in i32) (result i32)
    ;; push the first argument and the global on the stack
    local.get $in
    global.get $base
    ;; add together the first argument and the global
    i32.add
    ;; load an i32 from memory at the location we just computed
    i32.load
    ;; the value on the stack is returned
  )
)
```
