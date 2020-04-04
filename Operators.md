# Operators available in all versions
## aslong
Converts the top of the stack into a long, if possible.
## asdouble
Converts the top of the stack into a double, if possible.
## add
Pops the top two values on the stack and pushes their sum to the stack (adds them).
* `1 2 add` leaves `3` on the stack.
## sub
Pops the top two values on the stack and pushes their difference to the stack (subtracts them).
* `1 2 sub` leaves `-1` on the stack.
## mul
Pops the top two values on the stack and pushes their quotient to the stack (multiplies them).
* `2 3 mul` leaves `6` on the stack.
## div
Pops the top two values on the stack and pushes their quotient to the stack (divides them).
* `6 3 div` leaves `2` on the stack.
## lt
Pops the top two values on the stack and pushes true if the second value popped is less than the first, otherwise false.
* `4 2 lt` leaves `false` on the stack.
* `2 4 lt` leaves `true` on the stack.
* `3 3 lt` leaves `false` on the stack.
## lte
Pops the top two values on the stack and pushes true if the second value popped is less than or equal to the first, otherwise false.
* `4 2 lte` leaves `false` on the stack.
* `2 4 lte` leaves `true` on the stack.
* `3 3 lte` leaves `true` on the stack.
## gt
Pops the top two values on the stack and pushes true if the second value popped is greater than the first, otherwise false.
* `4 2 gt` leaves `true` on the stack.
* `2 4 gt` leaves `false` on the stack.
* `3 3 gt` leaves `false` on the stack.
## gte
Pops the top two values on the stack and pushes true if the second value popped is greater than or equal to the first, otherwise false.
* `4 2 gte` leaves `true` on the stack.
* `2 4 gte` leaves `false` on the stack.
* `3 3 gte` leaves `true` on the stack.
## eq
Pops the top two values on the stack and pushes true if the two values are equal, otherwise false.
* `4 2 eq` leaves `false` on the stack.
* `2 4 eq` leaves `false` on the stack.
* `3 3 eq` leaves `true` on the stack.
## neq
Pops the top two values on the stack and pushes true if the two values are not equal, otherwise false.
* `4 2 neq` leaves `true` on the stack.
* `2 4 neq` leaves `true` on the stack.
* `3 3 neq` leaves `false` on the stack.
## and
Pops the top two values on the stack and pushes true if both values are true, otherwise false.
* `true true and` leaves `true` on the stack.
* `false true and` leaves `false` on the stack.
* `false false and` leaves `false` on the stack.
## or
Pops the top two values on the stack and pushes true if either value is true, otherwise false.
* `true true or` leaves `true` on the stack.
* `false true or` leaves `true` on the stack.
* `false false or` leaves `false` on the stack.
## not
Pops the top value on the stack and pushes true if the value is false, otherwise true.
* `true not` leaves `false` on the stack.
* `false not` leaves `true` on the stack.
## dup
Duplicates the top value on the stack and pushes it to the stack.
`1 dup` leaves `1 1` on the stack.
`"test string" dup` leaves `"test string" "test string"` on the stack.
## pop
Pops the top value on the stack.
`1 pop` leaves nothing on the stack.
## print
Pops the top value on the stack and prints it.
`1 print` leaves nothing on the stack.
## println
Pops the top value on the stack and prints it and a trailing newline.
`1 println` leaves nothing on the stack.
## trace
Adds the top value on the stack to the tracelog along with a trailing newline. Does not pop it.
`1 trace` leaves `1` on the stack.
## showtracelog
Prints the tracelog. Does not touch the stack.
## cleartracelog
Clears the tracelog. Does not touch the stack.
# Raylib-only version operators
## @initwindow
Initializes raylib window. Pops three values: title (string), height (long), width (long).
* `200 400 "test window" @initwindow` initializes a window titled "test window" with a width of 200 and a height of 400.
## @windowshouldclose
Pushes a boolean to the stack representing whether the window should close (the user has closed the window).
## @closewindow
Closes the window.
## @showcursor
Shows the cursor.
`@showcursor`
## @hidecursor
Hides the cursor.
## @clearbackground
Pops RGBA (0-255 long) values off the stack and clears the background.
* `200 150 100 255 @clearbackground` clears the background with a color of 200 red, 150 green, 100 blue, and 255 alpha.