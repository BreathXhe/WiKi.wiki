### Code	Description
* 011	A syntax error.（语法错误）
* 021	An invalid inline option.（无效的内联选项）
* 022	An unpaired inline push directive.（未配对的内联push指令）
* 023	An unpaired inline pop directive.（未配对的内联pop指令）
* 111	Setting an undefined global variable.（设置一个未定义的全局变量）
* 112	Mutating an undefined global variable.（更改一个未定义的全局变量）
* 113	Accessing an undefined global variable.（访问一个未定义的全局变量）
* 121	Setting a read-only global variable.（试图设置一个只读的全局变量）
* 122	Setting a read-only field of a global variable.（试图设置一个全局变量的只读域）
* 131	Unused implicitly defined global variable.（未被使用的隐式定义的全局变量）
* 142	Setting an undefined field of a global variable.（试图设置一个全局变量的未定义域）
* 143	Accessing an undefined field of a global variable.（试图方位一个全局变量的未定义域）
* 211	Unused local variable.（未被使用的局部变量）
* 212	Unused argument.（未被使用的参数）
* 213	Unused loop variable.（未被使用的循环变量）
* 221	Local variable is accessed but never set.（试图访问一个未被设置的局部变量）
* 231	Local variable is set but never accessed.（设置了一个局部变量，但是从未被访问）
* 232	An argument is set but never accessed.（设置了一个参数，但是从未被访问）
* 233	Loop variable is set but never accessed.（设置了一个循环变量，但是从未被访问）
* 241	Local variable is mutated but never accessed.（更改了一个局部变量，但是从未被访问）
* 311	Value assigned to a local variable is unused.（未被使用的一个分配给局部变量的值）
* 312	Value of an argument is unused.（未被使用的一个参数的值）
* 313	Value of a loop variable is unused.（未被使用的一个循环变量的值）
* 314	Value of a field in a table literal is unused.（未被使用的表中字段）
* 321	Accessing uninitialized local variable.（访问未被初始化的局部变量）
* 331	Value assigned to a local variable is mutated but never accessed.（一个分配给局部变量的值被更改了，但是之前未被访问过）
* 341	Mutating uninitialized local variable.（更改了一个未定义的局部变量）
* 411	Redefining a local variable.（重定义了一个局部变量）
* 412	Redefining an argument.（重定义了一个参数）
* 413	Redefining a loop variable.（重定义了一个循环变量）
* 421	Shadowing a local variable.（覆盖了一个局部变量）
* 422	Shadowing an argument.（覆盖了一个参数）
* 423	Shadowing a loop variable.（覆盖了一个循环变量）
* 431	Shadowing an upvalue.（覆盖了一个上值）？
* 432	Shadowing an upvalue argument.（覆盖了一个上值的参数）？
* 433	Shadowing an upvalue loop variable.（覆盖了一个上值的循环变量）？
* 511	Unreachable code.（无法方位的代码）
* 512	Loop can be executed at most once.（循环最多可以执行一次）
* 521	Unused label.（没有被使用的标签）
* 531	Left-hand side of an assignment is too short.（赋值语句左侧变量太短）？
* 532	Left-hand side of an assignment is too long.（赋值语句左侧变量太长）？
* 541	An empty do end block.（空的do...end语句代码块）
* 542	An empty if branch.（空的条件分支）
* 551	An empty statement.（空语句）
* 561	Cyclomatic complexity of a function is too high.（函数的圈复杂度过高）
* 571	A numeric for loop goes from #(expr) down to 1 or less without negative step.（需要设置步长为负数）
* 611	A line consists of nothing but whitespace.（该行只有空格组成）
* 612	A line contains trailing whitespace.（改行包含尾部空格）
* 613	Trailing whitespace in a string.（字符串包含尾部空格）
* 614	Trailing whitespace in a comment.（注释中包含尾部空格）
* 621	Inconsistent indentation (SPACE followed by TAB).（缩进不一致）
* 631	Line is too long.（该行过长）