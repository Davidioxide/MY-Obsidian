# CS320 [[CS320]]
## General
### What is operator overloading?

Operator overloading is giving an operator multiple behaviors depending on the _**types**_ of its arguments.

#### Example1:

in python,

*Addition*
```python
1 + 1
```

*Concatenation*
```python
1 + 'a'
```

*List Concatenation*
```python
[1] + [1]
```

are doing something drastically different underneath, and they in fact don't share the same functionality. However, they do share the same operator - which means this operator has several different functionalities depending on the type of argument.
### Parametrized type? 

A parametrized type is a type that’s defined with type variables so it can work uniformly over any concrete type without being rewritten.

for example, the type `'a list` can be any type of list, like `int list`, `float list`, or `bool list` etc. 

### What is the difference between parametrized type (Ocaml) and generic type (Java)?

OCaml has pervasive type inference and uses polymorphic type variables very naturally. Java has generics, but its type system and syntax distinguish generic declarations and type arguments more explicitly.

It really isn't something meaningful though. for CS320, I would simply recommend thinking Ocaml parametrized type $\approx$ Java generic type.
### Does Ocaml have function signature? Do following programs exist at the same time, or do one shadow another?

```ocaml
let func1 (x:int) = x*2
let func1 (x:float) = x**2
```

No, Ocaml doesn't allow function overloading, thus the second function shadows (replaces) the first one.

### How does instantiating works, and why do we need them? 

$$
\begin{gathered}
\frac{\Gamma \vdash e_{1}:\tau_{1} \quad \Gamma ,x:\tau_{1} \vdash e_{2}:\tau}{\Gamma \vdash \text{let}\; x = e_{1} \text{in}\; e_{2}:\tau} 
\end{gathered}
$$

If $e_{1}$ is of type $\tau_{1}$, and we assigned it to $x$, then isn't it obvious that $x$ is also of type $\tau_{1}$? 

This is right, because once we establish that $e_{1}$ has type $\tau_{1}$, we know that the variable $x$, which is bound to $e_{1}$, also has type $\tau_{1}$. Since we have discovered this new fact, we extend the context with $x:\tau_{1}$ so that we can use this information when determining the type of $e_{2}$, where $x$ may be used.

### In the previous question, why is it only on the second premise, and how to determine when to instantiate that? 

It is only on the second premise because we don't need $x$ when determining the type of $e_{1}$. The variable $x$ is introduced by the `let` binding only after $e_{1}$has been evaluated/typed, so $x$ is only available in $e_{2}$.

###  Why use `assert (fun_ -> assert (g x = y))` in unit tests when `assert (g x = y))` alone tells us the output?

The following is an example of wrapping `assert` into a `fun _ -> assert`:
```ocaml
let split_by_ws_tests =

"split_by_ws tests" >:::
	[
	"empty string" >:: (fun _ ->
	assert_equal [] (split_by_ws ""));
	"all whitespace" >:: (fun _ ->
	assert_equal [] (split_by_ws "\n\n \n\t\n"));
	"basic example" >:: (fun _ ->
	assert_equal ["foo"; "bar"; "baz"] (split_by_ws "foo bar \nbaz"))
	]
```

```ocaml
let suite =
"Rpn calculator test suite" >:::
	[
	split_by_ws_tests;
	eval_tests;
	]
let _run = run_test_tt_main suite
```

We wrap the `assert` with an anonymous function because we don't want the `assert` to be evaluated immediately. For example, if we just assign it to a variable:
```ocaml
let test = assert_equal [] (split_by_ws "")
```

then it is evaluated immediately, and if it faults then an exception will be raised, and all the remaining expressions will not be evaluated until that exception is handled. 

On the other hand, if we wrap the `assert` in functions, we only evaluate them when we cal upon those functions. This is a method called "lazy evaluation"

In the code above, `run_test_tt_main suite` runs the test suite, and OUnit catches failures from individual tests so it can continue running the remaining tests.
### Capturing changes function behavior: give examples of 1. turning free variables into bound variables, 2. turning bound variables into free variables

1. Turning a free variable into a bound variable: 
   suppose we have $\lambda x.y$, if we were to substitute $x$ for $y$, then we get
   $[x/y]\lambda x.y = \lambda x.x$, which turns the free variable $y$ into a bound variable $x$
   
2. Turning a bound variable into a free variable:
   suppose we accidentally renamed the binder $x$ argument in $\lambda x.x$ into $y$ without renaming the corresponding bound variable in the function body,
   we get $\lambda y.x$, which turns the bound variable $x$ into a free variable $y$ 
   
an extra example for the second rule:
![[Pasted image 20261027214217.png]]
### Why does the first case of capture-avoiding substitution return the lambda unchanged when $x=y$?  
the rules:
$$
\begin{gathered}
[e/x](\lambda y.e_{1}) = 
\begin{cases}
\lambda y.e_{1} & x = y \\
\lambda y.[e/x]e_{1} & x\not = y, y \not\in FV(e) \\
\lambda z.[e/x][z/y]e_{1} & x \not = y, y \in FV(e), z \;\text{is fresh}\; \\
\end{cases}
\end{gathered}
$$
This rule exists because substitution must respect variable binding and preserve the meaning of lambda expressions.

First, we cannot blindly substitute every occurrence of $x$. Doing so could change the meaning of the function. For example,

$[5/x] \lambda x.x$

must not become $\lambda x.5$, because $\lambda x.x$ is the identity function, whereas $\lambda x.5$ is a constant function.

Second, we cannot simply rename the binder or its body arbitrarily, because doing so could change which variables are bound and which are free. Although alpha-renaming is permitted when performed correctly, it is unnecessary in this case.

The key observation is that when $x=y$, the lambda abstraction $\lambda x.e_{1}$ binds the occurrences of $x$ within its body. These occurrences belong to the inner lambda, not to the surrounding scope. Consequently, substitution for the outer $x$ must stop at this binder.

For example, consider

$\lambda x. \lambda x.x$

By beta reduction, we obtain

$[5/x]\lambda x.x$

Since the inner lambda also binds (x), the first case of the substitution rule applies:

$[5/x]\lambda x.x = \lambda x.x$

Thus, the expression reduces to

$(\lambda x.\lambda x.x) 5 =_{\beta} \lambda x.x$

The argument $5$ has no effect because the inner lambda shadows the outer parameter $5$.

In conclusion, the first case of capture-avoiding substitution ensures that substitution respects lexical scope: when the binder is the variable being replaced, substitution stops and the lambda abstraction remains unchanged. This preserves both the binding structure and the intended meaning of the expression.

*It's also important to realize the result of blindly apply substitute the argument, and three examples can show why this is harmful:*

if we define $[e/x]\lambda x.x$ in the three following ways:
1. $[e/x]\lambda x.x = \lambda e.e$. If we just replace every occurrence of $x$, then this lambda term is malformed, it doesn't obey the rule that it has a binder - in this case, the argument $e$ in $\lambda e.e$ can't serve as a binder, as a binder must be a variable.
2. $[e/x]\lambda x.x = \lambda e.x$. If we just replace the binder, it has the same violation as the case 1. Even if we were just to change the name of the binder into another name, like $[y/x]\lambda x.x$, it results in $\lambda y.x$, which changes the function behavior (it used to be an identify function)
3. $[e/x]\lambda x.x = \lambda x.e$. If we just change the function body, it changes the function behavior, for example, $[1/x]\lambda x.x = \lambda x.1$, which turns the function from identify function to a constant function. 

### How does naming work in ocaml when giving type, when to give `'x`: *cont*

For example, if we have 
```ocaml
let compose f g x = f (g x)
```

is the type of it `('a -> 'b) -> ('c -> 'a) -> 'c -> 'b`
or `('b -> 'c) -> ('a -> 'b) -> 'a -> 'c`? 

does it depend on when we read the argument, or does it depend on when we apply the argument? 

it depends on how we apply the argument, or, how we evaluate the body. 
### How to reason about the following code mean 

```ocaml
let id:'a . 'a -> 'a = fun x -> x
```

what does 
```ocaml
'a . 'a -> 'a 
```

It is a quantifier on the `'a` type, that is, for all type `'a` in the body, you can parametrize it with a different type. For example, if it is parametrized with `int`, then `'a -> 'a` is        `int -> int`


### How to understand if the we name the partially applied function in this case:  *cont*

```ocaml
let rec f x y = 
if x 
	then f y y 
	else y
in let g = f true 
in g false
```

this is because if we give it a name, then it should appear in the environment as a partially applied function. But in this case, if `g` function were to use it again, like what's shown below, then it should use the wrong definition of `f` 

## Ext
### What if we just want to do something if the condition meets, but nothing in every other scenario, then would it be hard to write such logic in Ocaml because an `if` statement must be followed by an `else` ? 

we can return "no meaningful value" by doing the following

```ocaml
if condition then do_something () else ()
```


### What is a dynamic dispatch? 

Dynamic dispatch is selecting the implementation of an overridden method at runtime based on the object's actual type.

for example, the `speak()` function can use different implementations based on the type at runtime.

```java
class Animal {
    void speak() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    void speak() {
        System.out.println("Woof");
    }
}
```
### What is lazy evaluation ?

Lazy evaluation is an evaluation strategy where an expression is not evaluated until its value is actually needed.

for example, 
```ocaml
let x = 10 + 20
```

When we do 
```ocaml
x + 5
```
, compiler might only see 
```ocaml
30 + 5
```

this is because under *Eager evaluation*, some expressions are evaluated before they are being executed, which is an evaluation strategy commonly used. 

But under *Lazy evaluation*, the value of an expression is only evaluated when it is being executed: 
```ocaml
let x = 10+20
```

and when we do 
```ocaml
x + 5
```
, compiler might see 
```ocaml
(10+20)+5
```

because under *Lazy evaluation*, the expression `x` is only evaluated when it is being used.
### Explain infinite type in Ocaml 

In the expression

```ocaml
let f x = x x
```

x must be of `'a`, but since x is applied to x, x must also be `'a -> 'b`, which means that previous `'a` is now parametrized to `'a->'b`. However, since x is `'a -> 'b`,  and is supplied to x, then it means that the function that takes x as input must be `('a -> 'b) -> 'c`. Now it is clear the type equation has no finite solution under OCaml's ordinary type system. 
### What are `monads`, `comonads`, and `functors` ? *cont*
## Ocaml 
### Ocaml mutability 

Most of types of variables in Ocaml are not mutable - we should think of them as being stored in memory directly, not with a reference. 

However, Ocaml also supports mutable data, with example of using `ref` keyword:

```Ocaml
let x = ref 10
```

Now, x is a mutable and can be changed via:

```Ocaml
x := 20
```

and then we retrieve it, showing:

```Ocaml
!x
```

```
20
```

### Can `match` keyword match `[1]` to `x::xs` as it is `1::[]` ? 

yes, as `[1]` is just `1::[]`.

# CS350 [[CS350]]
## General
### What is MPL (Multiple Programming Level)? 

The value of Multi Programming Level indicates the number of active programs that can be kept in memory. When MPL = 1, only one active program can be kept by OS in memory. But when MPL > 1, more programs can be kept by OS in memory. 

### Multiprogramming, multiprocessing, concurrency and parallelism

| Concept              | Core idea                                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Multiprogramming** | Keep **multiple programs/processes in memory** so the CPU can switch to another when one cannot proceed.                    |
| **Concurrency**      | Multiple computations **make progress during overlapping periods of time**; they do not necessarily execute simultaneously. |
| **Multiprocessing**  | Use **multiple CPUs/cores** to execute multiple processes/threads.                                                          |
| **Parallelism**      | Multiple computations **actually execute simultaneously** by using multiple execution resources.                            |
### What is the difference between the state of a block and a suspension? 

A block occurs when a process/thread cannot continue because it is waiting for some event or resource.

A suspension occurs when the OS deliberately prevents a process/thread from executing, even though it may otherwise be able to run. The process waits until the OS resumes it.

### Does the order of fields matter when we allocate memory using `malloc`? if we have `int int list[] int` where `list[]` is not specified with a size, then does C know to allocate 12 bytes for ints and rest for list? what if we have two lists? how does C know how to allocate the memory?

The order does matter when it comes to dealing with flexible array members, a flexible array member must be the last field of a struct, like this:
```C
struct bad {
	int a;
	int b;
	struct req list[];   // error: not at end of struct
	int c;
};
```

Only this version compiles:
```C
struct ok {
	int a;
	int b;
	int c;
	struct req list[];
};
```

On the other hand, Two flexible array members are not allowed in a struct. Only one flexible array member is permitted per struct, and it has to be the last member. With two, the compiler couldn't compute where the second one starts, because the first one's length isn't known.
### Why is $\rho =  \lambda \times T_{s}$ True? 

Because lambda measures the number of incoming requests per time unit, while $T_{s}$ measures the amount of time unit a request needs. Thus, $\lambda \times T_{s}$ means in a single time unit, what is the total amount of time unit needed. For example, if we have 5 requests per second and each of them requires 0.1 second to process, then the total amount of time we need is $5 \times 0.1 = 0.5$ seconds. That's $0.5$ seconds of busy time of 1 second (which is our time unit here), which means the server will be busy for $0.5$ seconds every $1$ second. That describes the utilization of our system, which is precisely 0.5. 
### Why is $q = \lambda \times T_{q}$ and $w = \lambda \times T_{w}$? True? 

$q$ is the number of requests in the whole system, while $w$ is the number of requests in the queue. Now, given that we know the arrival rate, we know how many requests come in a single time unit. 

Thus, if we do $\lambda \times T_{q}$, it is telling, there's $x$ requests coming this time unit, and each of them will spend $y$ time units in the system, the result is $x \times y$, now, just think about $y$ as the amount of time units, if we have $y$ time units, then the total number of requests we can get within this period is in average $x \times y$ requests. It makes sense since when a request spends $y$ time units in the system, the system is also accepting new requests at the rate of $\lambda$ at the same time, thus giving us the average number of requests. 

$w = \lambda \times T_{w}$ shares the same logic.

### Why is $q = \frac{\rho}{1- \rho}$ true for `M/M/1` systems? *cont*
### How to trigger a seg fault?
Segfaults, or segmentation faults, are generally triggered by illegally accessing memories:
*Dereference a null pointer*
```C
#include <stdio.h>

int main(void) {
	int *p = NULL;
	*p = 10;  // Likely triggers a segmentation fault
	return 0;
}
```
*Access memory through an invalid pointer*
```C
int main(void) {
    int *p = (int *)0x1;
    printf("%d\n", *p);
    return 0;
}
```
*Write to a string literal*
```C
int main(void) {
    char *s = "hello";
    s[0] = 'H';  // Undefined behavior; commonly segfaults
    return 0;
}
```
*Access an array out of bounds*
```C
int main(void) {
    int arr[3] = {1, 2, 3};
    arr[1000000] = 42;  // Undefined behavior
    return 0;
}
```
### Why `N*M/M/1` share the same performance with `M/M/N` in heavy load/ light load, but normally the `M/M/N` system has a better performance than `N*M/M/1` ? 

Because the mechanism of processing and distributing requests to servers is different. 

In `N*M/M/1`, there's `N` queues, and each time a new request arrives, we need to choose a queue to let it go to, which we normally decide by probability, for example if we have three queues then the probability of going to each queue is exactly $\frac{1}{3}$. 

In `M/M/N`, every request goes to a single queue, whenever a server becomes available, the request goes to that server and get processed. 

Now, in high and low load, the the distribution of requests in each queue in `N*M/M/1` is roughly the same, thus it has a similar performance as `M/M/N`, but in normal load, it is possible that the distribution is not uniform across servers, for example, we could have 

```
Queue1: X X X
Queue2: X X 
Queue3: 
```

since they are purely assigned by probability and we are unlucky here, as Queue 3 is literally idle and doing nothing while other servers are busy. The resource of server3 is thus wasted and we rely on other servers to process more requests in average, thus resulting in a worse performance compared to `M/M/N`, where no server will be idle. 
### What is $C$ in M/M/N?

In M/M/N system, the formula $q = \frac{\rho}{1-\rho}\times C+N\rho$ captures the average number of items in the system, where $C$ is typically the probability that an arriving request must wait (the Erlang C probability). In other words, $C$ is the probability that all $N$ servers are busy.
### What is the constant $A$ in the formula of M/G/1 *cont*
### What does it mean by no finite queue in the assumption of Jackson theorem?

It simply means that to apply Jackson Theorem, we need a premise that the queue is infinite.
### Why is it that the $\rho$ must be less than 1, and why do we use it as a sign to the fact that a system can reach steady state? 

Because when $\rho>1$, the requests arrive faster than the speed that server can process them, which means that the queue grows continuously, thus a stable steady state cannot exist.
### List the following scenarios: System capacity > / = / < the bottleneck capacity *cont*
### Why is it true that $T_{s} = \frac{1}{\mu}$ for some systems? 

This is because we say that $\mu = \frac{1}{T_{s}}$. $\mu$ means throughput, or how many requests can a system process in single time unit. $T_{s}$ means the time it takes to process a request, then $\frac{1}{T_{s}}$ should simply mean how many requests can be processed using 1 time unit.

Now, given that $\mu = \frac{1}{T_{s}}$, it is correct that $T_{s} = \frac{1}{\mu}$ mathematically.
### Does steady state of system imply the steady state of each component? 

Under Jackson's theorem and appropriate assumption, yet.
### How to judge if a system is in steady state
For models like M/M/1, we check if $\rho = \frac{\lambda}{\mu}$, 
for models like M/M/1/K, however, it can always reach steady state
### How to compute the utilization for M/M/N and N* M/M/1 systems? *cont*
### What is POSIX?

POSIX stands for Portable Operating System Interface. It is a family of standards that defines common interfaces between application programs and operating systems, so software can work across different POSIX-compatible systems with fewer changes.

POSIX specifies standard APIs and behaviors for operating-system services.

| POSIX feature      | Examples                             | Purpose                                |
| ------------------ | ------------------------------------ | -------------------------------------- |
| Process management | `fork()`, `exec()`                   | Create processes and run programs      |
| Thread management  | `pthread_create()`, `pthread_join()` | Create and coordinate threads          |
| Synchronization    | `pthread_mutex_lock()`               | Protect shared data                    |
| File operations    | `open()`, `read()`, `write()`        | Access files and I/O                   |
| Scheduling         | `sched_yield()`, scheduling APIs     | Influence or query scheduling behavior |

POSIX is a standard, not an operating system or a programming language.
### Explain the C error: `expression must be a modifiable lvalue` *cont*
### What is the difference between the following C code: 

```C
struct worker_params* the_params = 
malloc(sizeof(struct worker_params)*worker_count);
```


```C
struct worker_params the_params[worker_count];
```

both can be used as a list, but the first one is dynamically allocated can persist until `free()` call, whereas the second one defines an array whose lifetime only persist in its scope. 
### Is length awareness about the length of the queue (number of items) or the length of a job? 

It depends on the context, and it can refer to either the length of the queue or the length of a job. In CS350 specifically, it means the length of a job.
### What is `size_t` in C, and how is it different from `int`? 

In C, `size_t` is an unsigned integer type used to represent sizes and counts of objects in memory. `int` is a general-purpose signed integer type used for ordinary integer arithmetic. It typically has 8 bytes on 64-bit systems, whereas `int` typically has 4 bytes. It is suited to represent the size and counts of objects such as array since it is unsigned (so all of its bits are represented as positive integers) and it has 8 bytes, which can represent numbers much larger than `int` can do.
### What is the difference between a thread, a task, and a job?

A task is an abstraction for a process, and a job is a unit of computation for a task. 
A thread on the other hand, is the smallest unit of execution.
### What what is VRR (Virtual Round Robin)? 

It is a variation of round robin that has two queues of different priority as opposed to just one queue in the original version.

If a process is blocked on I/O or finished its work without finishing its quantum, it will be put into the aux queue, and unless the queue of the higher priority exhaust, the scheduler can't run any process in the lower priority queue.

### Why can we just say that $U = \sum\limits U_{i}$ for each task $i$ ? *cont*
### Explain why global EDF doesn't work that well *cont*
### What are the differences between Semiphores and Spinlocks? 

Semaphores can block wait on something while spinlocks can only busy wait on something.
### Explain OOO(Out of Order) processing and how is it beneficial to performance *cont*
### Explain the Dhall's effect and why some low-utilization taskset are not schedulable, even with large $N$ ? *cont*
### Understand this piece of concurrency code: *cont*

```
TheMale:
repeat
    wait(males);
    wait(turn);

    mcount++;

    if (mcount == 1)
        wait(lock);

    signal(turn);

    USE RESTROOM

    mcount--;

    if (mcount == 0)
        signal(lock);

    signal(males);
forever
```
## Ext
### How is exponential and poisson distribution related? *cont*
### How to see in real life if some events are of exponential or poisson distribution? *cont*

# CS413 [[CS413]]

## Ext

### How do conditioning logic work in lambda calculus? 

In lambda calculus, True and False are manually defined functions that takes two arguments:

$$
\begin{gathered}
\text{let}\;\text{TRUE } = \lambda x.\lambda y.x\\
\text{let}\;\text{FALSE } = \lambda x.\lambda y.y
\end{gathered}
$$
which works like:

```
TRUE A B -> A
FALSE A B -> B
```


## General
### Can we understand lambda functions as simply the shorthand expression of functions? what is the difference between lambda functions and normal functions without function names?

Lambda function is a simple and clean way to express a function. 

In math, a lambda function $\lambda x. x*2$ is functionally identical with a function $f(x) = x*2$, which means in math lambda function is indeed just another way to write the function and contains no extra meaning. 

However in programming languages, such as python, not only is lambda function nameless and cleaner, it is also different in scope and capability. 
### Is lambda calculus capable to express any function, including those functions having conditioning logics inside? 

Yes, but the expressions are different in the forms. 

### What is a waterfall model ? 

- *Requirements Analysis* – Gather and document what the customer or system needs.
- *System Design* – Plan the software architecture, database, interfaces, and other technical details.
- *Implementation (Coding)* – Developers write the actual program.
- *Testing* – Test the completed software to identify and fix defects.
- *Deployment* – Release the software for users.
- *Maintenance* – Fix problems and make necessary updates after release.
### Does python flask under the hood use React/next to build the webpage, and how does it update the page if it uses a static HTML ?

No, it doesn't use React/next to build a page, instead the user requests will be sent into flask server, and common approaches like render a new page directly or modify the page with Javascript are used
### What is a visitor?

A Visitor in the Visitor Design Pattern is an object that defines an operation to perform on other objects without putting that operation directly inside their classes.

for example: 
```Python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def accept(self, visitor):
        return visitor.visit_circle(self)


class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def accept(self, visitor):
        return visitor.visit_rectangle(self)
```

```Python
class AreaVisitor:
    def visit_circle(self, circle):
        return 3.14159 * circle.radius ** 2

    def visit_rectangle(self, rectangle):
        return rectangle.width * rectangle.height
```

instead of 
```Python
class Circle:
	def __init__(self, radius):
        self.radius = radius
    def circumference():
	    return self.radius ** 2 * math.pi
```

it essentially groups definitional logics together in a class that defines an object, and all operational logics together in a class that defines operations (in this case, visitors).

# CS552 [[CS552]]

## General
### What is the difference between `make oldconfig` and `make config` ?

`make oldconfig` means:
Take the existing old `.config`, compare it with the configuration options required by this kernel source, and update `.config` to account for new options.

`make config` means:
`make config` is the full, sequential configuration interface for the kernel.

It follows the following roadmap:
```
make config
    ↓
Read the kernel's Kconfig files
    ↓
Ask you about configuration options
    ↓
Generate/update .config
```
### Understand how the following bash commands work 

```bash
obj-m += hello-1.o
obj-m += hello-2.o

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

for the first two lines:

```bash
obj-m += hello-1.o
obj-m += hello-2.o
```

`obj-m` is a variable defined by the Linux kernel's build system (Kbuild), and it tells Kbuild which object files should be built as loadable kernel modules. These two lines essentially declares that these two `.o` files as build targets.

```bash
make -C /lib/modules/$(shell uname -r)/build
```

`make -C` means to change a directory to run `make`, it takes the first argument as the directory to go to run `make`. Thus, in the command above, it is going to `/lib/modules/$(shell uname -r)/build` to run `make` 

`M=$(PWD)` tells the kernel build system where the module's files are located.

The final argument `modules` tells the kernel build system to execute its `modules` target.

Which in general follows the sequence specified below:

- The kernel build system processes its `modules` target.
    
- Kbuild examines the external module directory specified by `M=$(PWD)`.
    
- It reads your module declarations, including `obj-m`.
    
- It builds the requested objects as loadable modules.
### If the symbolic names are resolved during when `.c` file is compiled to `.o` file, how are they resolved if the address isn't dynamically allocated directly? 

They are not resolved immediately into real physical addresses.

Rather, it follows conceptually the follow steps:

- Compilation: The compiler generates relocation entries in the `.o` file. These entries are instructions for the linker about which locations need fixing; they are not placeholders that get filled in first.
    
- Linking: The linker resolves symbols whose definitions are available and applies the corresponding relocations. It determines addresses or offsets in the executable's address space.
    
- Loading and runtime: The OS loader maps the executable into virtual memory. Any remaining dynamic relocations may be applied by the dynamic loader.
    
- Address translation: When the CPU accesses memory, the MMU translates virtual addresses into physical addresses using the page tables.


### Understand the following linker script: 
```
OUTPUT_FORMAT("ELF32-i386")
OUTPUT_ARCH(i386)
ENTRY(_start)
SECTIONS
{
	. = 0x1000;
	.prog:{*{.txt}};
}
```

1. Output file is in elf format 32 bits under i386 architecture.
2. Output architecture is i386
3. Specifies that `_start` is the executable's entry symbol
4. `SECTIONS { ... }` defines how input sections from object files are arranged into output sections. `.` is the linker's location counter. It represents the current address at which the linker is placing sections. Setting `. = 0x1000` means that the linker position the subsequent output sections beginning in `4096`, or `0x1000`. 
5. In `.prog : { *(.txt) }`, `.prog` is the output section name, and the right side describes which input sections go into it. Here, it is using regex to match all input sections named `.txt` from all input object files.


### Understand the following Makefile bash line:
```bash
dd bs=1 if=memos of=memos-1 skip=4096 count=512
```

`dd`: copy and convert
`bs`: block size, `bs=1` sets the block size into 1 byte
`if`: input file
`of`: output file
`skip=4096`: skip 4096 blocks, or in this case 4096 bytes
`count=512`: copy over 512 blocks

notice here we are not using the convert functionality of `dd` copy and convert. 
If we want to use it, we can add `conv = xxx` to specify the conversion, and the common functionalities are as follows:

| Option         | Meaning                                                                             |
| -------------- | ----------------------------------------------------------------------------------- |
| `conv=ucase`   | Convert lowercase letters to uppercase                                              |
| `conv=lcase`   | Convert uppercase letters to lowercase                                              |
| `conv=sync`    | Pad each input block with null bytes if it is shorter than the specified block size |
| `conv=notrunc` | Do not truncate the output file when opening it                                     |
| `conv=ascii`   | Convert EBCDIC to ASCII                                                             |
| `conv=ebcdic`  | Convert ASCII to EBCDIC                                                             |
### What is the GRUB?

GRUB (GRand Unified Bootloader) is a program that loads an operating system kernel into memory and transfers control to it.
### What is the difference between `GRUB stage1`, `GRUB stage1.5` and `GRUB stage2` and what does each of them do?

GRUB is a bootloader that loads an operating system's kernel into memory and transfers control to it. The differences between GRUB Legacy (often called GRUB 1), GRUB 1.5, and GRUB 2 mainly concern how the bootloader is stored, how it accesses filesystems, and how it loads the next stage.

- Stage 1: A small bootloader, typically stored in the MBR, loads the next stage.
- Stage 1.5: Optional intermediate code that understands the filesystem well enough to locate Stage 2.
- Stage 2: The main bootloader, which provides the menu, loads the kernel, and passes boot parameters.
### What is an ioctl? *cont*
### What are symbols?

A symbol is named entity that the compiler/linker records so that references to it can be resolved. For example, it could be a function, a list, or primitives.

### What is bootstrap? 

Bootstrapping is the process of starting a system using a small, initial mechanism that enables it to load or build the more complex system that follows. It is the process of starting the computer before OS is available.
### What are hypervisors?

A hypervisor is software (or firmware) that creates and manages virtual machines (VMs), allowing multiple operating systems to run on the same physical computer while sharing its hardware resources.
### What is a `fork()` syscall?

`fork()` is a Unix/Linux system call that creates a new process by duplicating the calling process.

It is commonly used when a program needs to create another process to perform work independently. For example, a shell can use `fork()` to create a child process that executes a command.

When `fork()` succeeds:

- Both processes execute the same code, continuing from the instruction immediately after `fork()`.
- Then, it returns twice, once to the parent process and once to the child process:
	- The child receives `0` as the return value of `fork()`.
	- The parent receives the child's PID as the return value of `fork()`.

thus, looking at the following program, for example:
```C
pid_t pid = fork();
if (pid == 0) {
    // Child process
} else if (pid > 0) {
    // Parent process
} else {
    // Error: fork() failed
}
```

This works as the parent program receives the `pid` of child, if `fork()` succeeds (denoted by the second branch) whereas the child process would receive a `0` upon the successful creation of process. If a child needs to know the `pid` of itself, it can call `getpid()`.

*Notice that at success of `fork`*, it marks the page table of both the parent and child process as read-only, such that child's attempt to write will trigger COW after triggering a page fault. 
### What is a `vfork()` and how is it different from `fork`? 

`vfork()` was designed as an optimization for a common pattern: creating a child process that immediately calls `exec()` to run another program.

The core difference is that the parent is suspended until the child successfully calls an `exec()` function or exits using `_exit()`.

We might use `vfork()` when we want to preserve the parent process while executing another program. *Since `exec()` replaces the program image of the process that calls it, using `vfork()` allows the child to replace its program image with that of the new program (the callee program) while preserving the parent's program image.*

### What is `exec()`?

In operating systems, `exec()` is a system call used to replace the current process's program with a new program.

More precisely, on Unix-like systems, `exec()` usually refers to a family of functions, such as `execl()`, `execv()`, and `execve()`.

`execl()`: Pass arguments as a list:
```C
execl("/bin/ls", "ls", "-l", "/home", (char *)NULL);
```

`execv()`: Pass arguments as an array:
```C
char *args[] = {"ls", "-l", "/home", NULL};

execv("/bin/ls", args);
```

`execve()`: Explicitly specify the environment:
```
execve(path, argv, envp);
```

```C
char *args[] = {"ls", "-l", NULL};
char *env[] = {"MY_VAR=hello", NULL};

execve("/bin/ls", args, env);
```

### What is `Copy on Write` (COW)?

Copy-on-Write (COW) is a memory-management technique in which multiple processes initially share the same physical memory, and the OS creates a separate copy only when one of them attempts to modify that memory.

This is designed this way as it can be inefficient when the child calls `exec()`, its old address space is discarded and replaced with the new program's address space.
### What is a thread? 
A thread is the smallest unit of execution that an operating system can schedule. It’s a single sequence of instructions running within a program
### What is the difference between an `elf binary` and a `binary` file?

ELF stands for Executable and Linkable Format. It is a file format commonly used for Linux executables, object files, and kernels. It contains metadata such as program headers, section headers, symbol tables, and relocation information, which tools such as `nm` can interpret. In contrast, a raw binary file contains the program's bytes without the ELF structure and associated metadata. It therefore does not inherently provide information about sections, symbols, or how the program should be loaded.

### How does operating system create private copies for the child process? where are the private copies located?

It is located somewhere else in the physical RAM and not in the shared memory between the parent and child process, following the sequence below:

- The child tries to write to a shared page.
- The CPU detects that the write violates the page's permissions and raises a page fault.
- The OS handles the fault by allocating a new physical page in RAM and copying the original page's contents into it.
- The OS updates the child's page table to point to the new page and makes it writable.
- The CPU resumes the child, which can now modify its private copy.

### What is the difference between full virtualization and paravirtualization?

- Full virtualization: The hypervisor provides virtual hardware so that an unmodified guest OS can run as if it were on a physical machine.
- Paravirtualization: The guest OS is aware of the hypervisor and communicates with it through a special interface to perform certain operations more efficiently.
### Why can't we move immediate value from segment to register, and in which specific systems / versions of systems is it true?

The first thing to understand is that we are using GNU's AT&T syntax here, which is different from intel syntax:

GNU's AT&T syntax
```
instruction source, destination
```

intel syntax
```
instruction destination, source
```

Now, using GNU's AT&T syntax, lets look at a piece of code:
```asm
movw $0x10, %ax    # Valid: immediate -> AX
movw %ax, %ds      # Valid: AX -> DS
movw $0x10, %ds    # Invalid: immediate -> DS
```

The third instruction is invalid because x86 does not define a `MOV` encoding that transfers an immediate operand directly into a segment register. AT&T syntax cannot change which instruction encodings the processor supports.

Thus, we need to move the value into a general purpose register, and from there we move it to a segment register.
### Interrupt responsiveness: interrupt has two parts, which the first part can't be interrupted but the second part can be

This design splits interrupt handling into two parts: the first part performs urgent work immediately, typically with interrupts disabled, while the second part can be deferred and executed later. This is because the CPU needs to respond to an interrupt promptly, but it also needs to avoid letting one interrupt handler occupy the CPU for too long, preventing other interrupts from being handled. By deferring the non-urgent work to the second half, the CPU can finish the immediate handling quickly and respond to other pending interrupts sooner.
### If we want to do something different, why don't we just use make a new process using a completely different piece of code that is dedicated to do it? Using `fork`, we need to do things in the same code and duplicate the process, and execute the code depend on if the current process  is a child/parent. 

The key insight is that a child process often needs to inherit the parent's execution environment, not necessarily continue running the same program.

With `fork()` and copy-on-write:
- Context inheritance: The child starts with the parent's memory state, environment, working directory, and file descriptors, subject to specific inheritance rules.
- Efficiency: Memory pages are initially shared rather than immediately copied in full.
- Flexibility: The child can modify its environment, configure I/O redirection, and then call `exec()` to run an entirely different program.
- Independence: After `fork()`, the parent and child are separate processes. Changes to ordinary private memory in one do not automatically affect the other.

### What is `ds:si` and what is `ss:sp`? 

First, we need to know the definition of these:
- `SS`: Stack Segment: Identifies the segment used for stack operations
- `SP`: Stack Pointer: Holds the offset of the top of the stack
- `DS`: Data Segment: Default segment for many ordinary data accesses
- `SI`: Source Index: Holds an offset commonly used to access source data, especially in string operations

The CPU uses `ss:sp` to reference a place in stack, in fact, when we push into the stack, the CPU decrement `sp` by the corresponding size and pushes the data into the position freed up. On the other hand if we pop that data, the `sp` will increment by the corresponding size. 

On the other hand, `DS:SI` identifies a memory location from which the CPU can access data
### What makes a program bootable? and what is a master boot record?

A program is bootable if the computer's startup process can load it and transfer control to it, without relying on an already-running operating system to launch it.

The Master Boot Record (MBR) is a data structure located in the first sector of a disk using the traditional MBR partitioning scheme.

The master boot record has the following layout:
- Boot code — 446 bytes
- Partition table — 64 bytes
- Boot signature — 2 bytes

The BIOS reads the first sector of the boot disk, where the MBR (Master Boot Record) is located, into memory. It checks the boot signature at the end of the sector, and if the signature is valid, it transfers control to the boot code in the first 446 bytes of the MBR, allowing that code to execute.
### What is the difference between read mode and protected mode?

The difference is Real mode has a limited conventional address space, but it does not generally enforce memory protection. Protected mode supports a much larger address space and can restrict which memory regions a program is allowed to access.

#### Real mode
Real mode is the CPU's initial operating mode after a traditional x86 processor reset. In a legacy BIOS boot process, the BIOS starts the boot code in real mode.

In real mode, the CPU uses 16-bit segment registers and 16-bit offsets to form addresses.
Thus, The physical address is calculated as:

$$
\begin{gathered}
\;\text{physicial address}\; = \;\text{segment}\; \times 16 + \;\text{offset}\;
\end{gathered}
$$

#### Protected mode
Protected mode is an x86 operating mode introduced with the Intel 80286 and substantially extended by later processors.

It allows an operating system to establish controlled memory access, privilege levels, and—on 32-bit x86 systems—32-bit addressing capabilities.

Thus, a segment register generally contains a segment selector, not a direct segment base address.
### What is `GNU`? 

GNU is a free-software project that develops an operating system and a collection of software development tools.

Some of the most important tools we used today to build object and executables from `.c` files are from GNU: `gcc`, `ld`, `as`, `gdb`, `make`
### What is Multiboot? 

Multiboot is a bootloader–kernel interface specification. It defines conventions that allow a compatible bootloader, such as GRUB, to load an operating-system kernel and pass it the information it needs to start.
### What is `I/O bound process` and what is `CPU bound process`, how to judge which one bounds the process?

An I/O-bound process spends most of its time performing or waiting for input/output operations rather than using the CPU; A CPU-bound process spends most of its time performing calculations or executing instructions on the CPU.

To judge them simply look at its CPU burst time and I/O waiting time, if one of them is larger than the other, the process is bounded by that.
### What is a profiler that profiles the workload of a program ?

A profiler is a tool(program) that measures how a program behaves while it runs. It helps us understand the program's workload, including how much CPU time it consumes, where it spends that time, how much memory it uses, and how frequently different operations occur.

| Metric              | What it tells you                                                             |
| ------------------- | ----------------------------------------------------------------------------- |
| CPU time            | How much processor time the program consumes                                  |
| Wall-clock time     | How long the program takes in real time                                       |
| Function-level time | Which functions consume the most execution time                               |
| Call counts         | How frequently each function is called                                        |
| Memory usage        | How much memory the program allocates or retains                              |
| I/O activity        | How much time or activity is associated with disk or network operations       |
| Cache behavior      | How frequently the program experiences cache misses and other hardware events |
### What is dynamic priority and what is static priority and what's the difference between them?

Static priority means that a process is assigned a priority that stays the same while it runs.
- The operating system assigns each process a priority.
- The priority does not change during execution.
- The CPU generally selects the ready process with the highest priority.
- A low-priority process may wait a long time if higher-priority processes keep arriving. This is called starvation.

Dynamic priority means that a process's priority can change while it runs or waits.
- The operating system adjusts priorities based on factors such as waiting time, CPU usage, or process behavior.
- A process that has waited too long may receive a higher priority.
- This can help prevent starvation and improve responsiveness.
- The CPU scheduler reevaluates priorities as needed.
### What is the difference between response time and turnaround times? 
*notice that CS350 might define this differently.*

- Response time: Time from a job's arrival until it first gets CPU service (or produces its first response, depending on the system).
- Turnaround time: Time from a job's arrival until it completes.
  
or, 
$$
\begin{gathered}
\;\text{Response time}\; = \;\text{First start time}\; - \;\text{Arrival time}\;\\
\;\text{Turnaround time}\; = \;\text{Completion time}\; - \;\text{Arrival time}\;
\end{gathered}
$$
### When is making a thread better than making a child process, and vice versa? 

The core trade-off is sharing vs. isolation. Threads share memory, so they’re fast and convenient but risky. Processes are walled off from each other, so they’re safer but heavier.

Thus, if we value sharing and want cheap workers (thread creation is generally cheaper than a child process), then creating a thread might be ideal, whereas if we need to do something that doesn't share a lot of data, which means it values isolation more, then it is ideal to create a child process. 

Also, if there's a seg fault in one thread, then all threads die, because they share the same address, whereas a multi processing program has its child processes survive as they have separate memory address.
### What is a spinlock? 

It is a a loop that repeatedly checks a condition.

for example
```c
while (lock_is_taken) {
    // Spin: keep checking
}

// Acquire the lock and enter the critical section
```
in this piece of code, if the lock is taken, then the process or thread is going to stuck inside the loop, until the condition is false.
## Assembly
### What is `.org` and `.byte`

In GNU assembler (`as`), `.org` sets the location counter to a specified position, filling any gap between the current position and the target position.

In GNU assembler (`as`), `.byte` tells the assembler to place one or more 8-bit values (one byte each) into the output at the current location.

for example, 
```asm
# This is going to be in our MBR for Bochs, so we need a valid signature
.org 0x1FE

.byte 0x55
.byte 0xAA
```

- `.org 0x1FE` tells the assembler to move the current location to offset `0x1FE` (510 in decimal) within the current section.
- If the current location is earlier than 510, the assembler fills the intervening space with zeros by default.
- `.byte 0x55` writes one byte at offset 510.
- `.byte 0xAA` writes one byte at offset 511.


### What is `.asciz` 

`.asciz` is an assembler directive, commonly supported by GNU `as`, that defines a string in memory and automatically appends a null terminator (`\0`). It puts the string into the current memory pointer and increment the memory counter by the corresponding size. 
### What are these sections: `bss data text` in assembly

`.text` — program instructions
`.data` — initialized global or static variables
`.bss` — zero-initialized or uninitialized global/static variables
### Understand the reason of the `add` in the following code:
```asm
mov [es:mmap_ent], bp # store the entry count
clc # there is "jc" on end of list to this point, so the carry must be cleared
mov al, bp
add al, '0'
call print_char
ret
```
## Exp
### "A kernel is a trusted part of an operating system" 

A kernel is a part of code that operating system fundamentally relies one and thus is given the right to perform more privileged/sensitive operations.
### How is JVM, Java virtual machine a "virtual machine"? 

The Java Virtual Machine (JVM) is a software-based execution environment that runs Java bytecode. It acts as an intermediary between Java applications and the underlying hardware, providing an abstract machine with its own instruction set and execution model.

When a Java program is compiled, the Java compiler translates its source code into bytecode rather than directly into machine instructions for a specific processor. The JVM executes this bytecode by interpreting it or compiling it into native machine code that the host CPU can execute.

One of the JVM's main advantages is platform independence. Different computers may use different processor architectures, such as x86 or ARM, and different operating systems, such as Windows, Linux, or macOS. As long as a compatible JVM implementation is available, the same Java bytecode can run across these platforms with little or no modification to the application.

The JVM also provides important runtime services, including memory management, garbage collection, exception handling, and support for multithreading. These services reduce the amount of low-level infrastructure that application developers need to implement themselves, making Java programs easier to develop and maintain.

Overall, the JVM separates application code from the details of the underlying hardware and operating system. This abstraction improves portability and provides a consistent execution environment, allowing developers to focus on application logic rather than implementing platform-specific execution mechanisms.
# Review Queue

## CS320
- [x] if must else
- [x] ('a -> 'a -> 'b) -> ('c -> 'a)->'c->'b
- [x] $\Gamma , .\dots$
- [x] side condition
- [x] `let f (x,y,z) = x y z` what is the type
- [x] review the whole lecture on 9/24 
- [x] `let h p q = List.filter(fun i -> p i && q i)`
- [x] review assign4
- [x] `fold_right`
- [x] `option chain`
- [x] take notes on `fold_right` and `fold_left`
- [x] record different types of derivations
- [x] review the graded homework
- [x] `if x then if x then x else x`
- [x] pipeline operator `|>`
- [x] review typing and semantic derivation
- [x] `>:::`
- [x] `>::`
- [x] `let (let*) = Option.bind`
- [ ] practice making tests
- [x] review folding
- [x] `BNF` syntax, or Backus Naur Form Grammars `<expr>::=<expr> <expr>`
- [x] In `sub(10 add(add(1 2) add(2 3)))`, why can't we reduce the right side directly into a number? 
- [ ] `y combinator`, or fixed point combinator ? 
- [x] review slides 10/22
- [x] take notes on workshop 10/27
- [x] capture-avoiding substitution
- [x] ask instructor about the first rule of substitution on the fact it works on `lambda x. lambda x.x`
- [x] evaluate under binder and evaluate not under binder
- [x] review how to bring and populate context
- [x] if `refl` rule always needed for multi step derivation?
- [x] review how to construct a parsing tree
- [ ] begin and end
- [ ] review the induction slides
- [ ] review the environment
- [ ] review question 7 in assing8
- [x] in substitution, do we assume that we can add parenthesis? if the resulting expression is an application?
- [x] the way to observe the application as a substitution into the body
- [ ] figure the way for temporal assignment of type parameters
- [x] How to do a type derivation
- [x] CBV and CBN are just evaluation strategies, but avoid capture is a core unless evaluation by closure.
- [x] what are the differences between big step semantics and small step semantics
- [x] what are the differences between deterministic and CBV and CBN
- [x] Should the `refl` rule always be used, even if the beta reduction gives the result directly?
- [x] ask about the problem 1 in midterm2 prac2
- [ ] What does it mean by evaluate under binders? 
- [ ] `when` clause
- [ ] what are the differences between principle type and monotypea
- [ ] `union find` data structure


## CS350
- [x] thrashing
- [x] *little's law*
- [x] finish the notes
- [x] NIC
- [x] take notes on newly defined reliability *record and update*
- [x] take notes on predictability
- [x] $\lambda h$ means the average arrival rate in a time period, but why?
- [x] why is $\lambda h$ also the probability of one or more arrivals
- [x] $\mu h$ means the average "leaving" rate
- [x] review lecture slides from 26/9/23
- [x] queueing effect
- [x] how is the dequeue protected when queue is empty
- [x] $\rho$ and $q$ being proportional (non-linear)
- [x] $\Pr\left[ S_{k} \right]$ being the pr to be rejected? why
- [x] little's law has the caveat that every item eventually gets out
- [x] in M/M/1/K system, why could $\rho = 1$ always
- [x] Complete all formulas of different systems
- [ ] review the lab in 10/2
- [x] why N* M/M/1 share the same performance with M/M/N in heavy load?
- [x] how does N* M/M/1 have better performance then the M/M/N in N= 2?
- [x] the coordinating effect is encoded in the formula of M/M/N
- [x] what is $\mu$ max throughput and why is it defined as $\frac{1}{T_{s}}$
- [x] regrade request for eval1
- [x] how to calculate capacity through the bottleneck
- [ ] "The capacity of the bottleneck determines the capacity of the system"
- [x] find $T_{s} \text{total}$ 
- [ ] record the notes in lab10/9
- [x] review jackson theorem
- [x] ask about $\frac{p}{(1-p)}=0.25$ 
- [x] finish the note on lec 10/13
- [ ] review M/M/1/K *imp*
- [x] solve midterm1 question 5 C
- [x] processor
- [x] a resource is stateful if the time of serving a request is impacted by history?
- [x] "The resource is stateful, the order of execution can impact service time for some of the tasks; The resource is stateless, the order of execution doesn't impact service time "
- [x] FIFO: run to completion, non-preemptive
- [x] work conserving
- [x] review lecture 10/21 about RR
- [x] review GPS
- [x] virtual round robin
- [x] define slowdown and speed up
- [x] practice `getopt()`
- [x] ask professor about response time and turnaround time
- [x] $\hat{C}_{n+1}=\hat{C}_{n} + \frac{1}{n}(C_{n} - \hat{C}_{n})$ equivalent to $\frac{1}{n}\sum\limits^{n}_{k=1}C_{k}$
- [ ] review slides on 10/26
- [x] define stateful
- [x] finish the note on different average strategies
- [ ] review slides on 11/4
- [x] explain why RM is a preemptive schedule
- [x] how to check the schedule-ability of RM? is the claim "the task with the longest period doesn't miss its first deadline" conclusive?
- [x] add formula for RMFF
- [x] add notes on the fact that as long as sum of U<=1 , EDF is schedule-able
- [x] Dhall's effect
- [x] what is data race and racing condition
- [ ] review slides in 11/11
- [x] review banker's algorithm
- [x] review jackson's theorem
- [x] review peterson's and dekkar's algorithm
#### Homework

- [x] protect add_to_queue in parent thread with semaphores
- [x] realloc mutex list in register_new_image
- [x] `sem_wait(mutex_list[img_id]); sem_wait(images_mutex);` and `sem_post(mutex_list[img_id]); sem_post(images_mutex);` is it of the correct order and how to reason about it?
- [x] I think that `sendImage()` also needs to be protected since it also uses file descriptor
## CS413

- [x] explore more about lambda calculus
- [x] add notes on AST: Abstract syntax tree to CS413
- [x] learn how to write a spec
- [ ] review lab5
- [ ] Understand how the `D0E` abstract syntax lambda calculus is implemented
- [x] understand how the avoid capture name or name switching rule is implemented in hw4
- [ ] complete the note on testing
- [ ] What is REST API
- [ ] How does church encoded-lambda know that the representation of a numeral is a not a function definition? 
- [ ] What is a fix and what is the difference between a `lam` and a `fix`
- [ ] take notes on the recursion lambda on slides 10/27
- [ ] clerk
- [ ] python generators
- [ ] review rpc
- [ ] thunk
- [ ] continuation
## CS552
### General
- [ ] XAPIC + PCIe architecture
- [ ] the context is saved in the kernel stack
- [ ] Synchronous/Async IO
- [ ] dual mode -> we have two mode bits, where 00 represents kernel space and 11 (base ten 3) represents user space. *record*
- [ ] system D/init
- [x] physical address = segment: offset
- [x] trap 
- [ ] review the lab
- [x] `fork()`
- [x] `vfork()`
- [x] `Copy on Write` (COW)
- [ ] `pthread`
- [ ] `pthread join`
- [ ] `kernel threads`
- [ ] `light-weight processors`
- [ ] `bound thread`
- [ ] `pthread_atfork()`
- [ ] thread specific data
- [ ] coroutine
- [ ] gtk CLI
- [ ] performance objectives
- [ ] review rate monotonic priority
- [ ] `EEVDF` Earliest Eligible Virtual Deadline First
- [ ] practice printing in assembly
- [ ] download course slides and add pictures into the note
- [ ] review slides 10/27

### Commands - standalone
- [x] `insmod`
- [x] `dmsg`
- [x] `rmmod`
- [x] `strace`
- [x] `ldd`
- [x] `nm`
- [x] `objdump`
- [x] `strip`

### Assembly
- [ ] `lodsb`
- [ ] `call *sys_call_table(,%eax,4)` and what is `*` doing?
- [ ] `int $0x80 #call kernel` ?
- [ ] `lea`
- [x] `.org` and `.byte`
- [x] `.asciz` 
- [x] `. = 0x1000` in assembly file
- [ ] `movb $'b, %al`
- [x] `bss data text` sections

### C
- [ ] `pthread_getspecific()`
- [ ] `pthread_key_create()`
### Abbreviations
- [ ] `ioctl` Input/Output Control
- [x] `IRQ` Interrupt request
- [ ] `PCI` Peripheral Component Interconnect
- [ ] `PIR` PCI Interrupt Routing
- [ ] `APIC` Advanced Programmable Interrupt Controller
- [ ] `LAPIC` Local Advanced Programmable Interrupt Controller
- [ ] `MSI` Message Signaled Interrupts
- [ ] `SSH` Secure Shell
- [ ] `KVM` kernel virtual machine
- [ ] `POST` power-on self-test
- [ ] `IVT` interrupt vector table
### Homework
#### Primer
- [ ] `_IOR(0,6,arbitrary argument)`
- [ ] `inb()`and `outb()`
- [ ] how did we filter break code *record*
- [ ] review ioctl
- [ ] watch ioctl youtube video
- [ ] finish looking at the primer examples
#### Memos
- [x] what does it mean to be bootable
- [x] real mode limited addressability
- [x] real mode diff protected mode
- [ ] `x86 calling conventions`
- [x] `elf binary`
- [x] `dd bs=1 if=memos of=memos-1 skip=4096`
- [x] `ss:sp`
- [x] `ds:si`
- [x] `AH`
- [ ] Process Control block and task struct in `sched.h`
- [x] `I/O-bound processes`
- [x] `CPU-bound processes`
- [x] OSDEV: real mode vs protected mode
- [x] master boot record
- [x] GRUB1, GRUB1.5, GRUB2
- [x] `Multiboot` *record*
- [x] what is `GNU`, `GNU ld`
#### Micro
- [ ] GDT
- [ ] LGDT
- [ ] what is the difference between code-segment register and segment register