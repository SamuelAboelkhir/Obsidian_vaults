---
tags:
- Math
MOC: Sciences
Course: "https://www.coursera.org/specializations/algebra-elementary-to-advanced"
---
[[_0000 Home|Home]] | [[_0004 Sciences MOC|Back to Sciences MOC]] | [[SC Mathematics index|Back to index]]
# Linear Functions
## Introduction to functions

A **function** is a relationship between a set of inputs and a set of outputs, where each input corresponds to exactly one output.

The input is the **independent variable** and the output is the **dependent variable**.

The set of possible inputs for the function is called the **domain** and the set of all possible outputs is called the **range**.

Functions are often written in **function notation**. y = f(x) is read as "y equals f of x." This notation means that y, the dependent variable, is a function of the independent variable x. We input a value of xxx to find a corresponding value of y.

### Graphs of functions

When we graph a function, the input or independent variable corresponds to the horizontal axis (the x-axis). The output or dependent variable corresponds to the vertical axis (the y-axis).

We can use a test to determine whether or not a given graph in the xy-plane corresponds to a function.

The **vertical line test** states that if a vertical line passes through a graph more than once, then that graph does not represent a function.

## Linear functions

A **linear function** is a function of the form f(x) = mx + b, where m and b are constants.

The graph of a linear function is a straight line with slope m and y-intercept (0,b).

### Calculating Slope

If you know the coordinates of two points on a line, then you can find its slope.

The slope of the line that contains the points (x1,y1) and (x2,y2) is given by the formula

$m = \frac{y2−y1}{x2−x1}$

The slope is equal to the change in y-coordinates (the vertical change) over the change in x-coordinates (the horizontal change). For this reason, the slope formula is sometimes summarized as

$slope=\frac{rise}{run}$.

### Parallel and Perpendicular Lines

**Parallel lines** are lines that never intersect. Parallel lines have the same slope.

A line that is parallel to a line of slope m has slope m as well.

**Perpendicular lines** are lines that intersect at a right angle (90∘).

A line that is perpendicular to a line of slope m has $slope −\frac{1}{m}$.

### Forms for Linear Functions

There are two main forms used to write equations of lines: **slope-intercept form** and **point-slope form**.

You can use either form for any line. Depending on the information you have about a line, one form may be quicker to write than the other.

**Slope-Intercept Form**

$y=mx+b$

m is the slope of the line.

(0,b) is the y-intercept of the line.

**Point-Slope Form**

$y−y_0=m(x−x_0)$

m is the slope of the line.

(x0,y0) are the coordinates of any chosen point on the line.

## Transforming Graphs of Functions

Modifying a function expression causes changes in its graph.

In the table below, f(x) is a function and a is a positive real constant.

| Expression | Transformation                        |
| ---------- | ------------------------------------- |
| f(x+a)     | Horizontal shift a units to the left  |
| f(x−a)     | Horizontal shift a units to the right |
| f(x)+a     | Vertical shift a units up             |
| f(x)−a     | Vertical shift a units down           |
| a⋅f(x)     | Vertical stretch by a factor of a     |
| f(a⋅x)     | Horizontal shrink by a factor of a    |

The first four transformations listed in the tables all shift the graph. In these transformations, _the shape of the graph does not change_, it is simply moved to a different location in the plane.

The last two transformations listed in the table do _change the shape of the graph_. Unlike adding a constant, multiplying either x or f(x) by a constant stretches or shrinks a graph.

# Quadratic Functions

A **quadratic function** is a function of the form $f(x)=ax^2+bx+c$, where a,b,c are real numbers and a ≠ 0.

## Graphing Quadratics (Parabolas)

The graph of the quadratic equation $y=f(x)=ax2+bx+c$ is a curve called a **parabola**. Parabolas can open either downward or upward - one of each type is graphed below.

![[Pasted image 20261124003543.png|671]]

### Up or Down?

The direction that the parabola $y=f(x)=ax2+bx+c$ opens is determined by the leading coefficient, a.

- If a > 0, then the parabola opens upward.
- If a < 0, then the parabola opens downward.

For the graph above,

- The red curve is the graph of $y=x^2−2x+2$. In this case a = 1 is positive, so the parabola opens upward.
- The blue curve is the graph of $y=−x2−2x+1$. In this case a = −1 is negative, so the parabola opens downward.

### The Vertex

The point in the middle of the parabola is called the **vertex**.

The vertex is the _highest point_ on a parabola that opens _downward_.

The vertex is the _lowest point_ on a parabola that opens _upward_.

The vertex can be thought of as the "turning point" of the parabola - where the parabola stops falling and begins to rise, or vice versa.

The x-coordinate of the vertex of $y=ax^2+bx+c$ is $x=−\frac{b}{2a}$.

The parabola is perfectly symmetrical across the vertical line that passes through the vertex.

In the graph above,

- (−1,2) is the vertex of the blue parabola. It is the highest point on the parabola. To the left of (−1,2) the graph is rising, and to the right of (−1,2) the graph is falling. The parabola is symmetrical across the vertical line that passes through the vertex, x = −1x.
- (1,1) is the vertex of the red parabola. It is the lowest point on the parabola. To the left of (1,1) the graph is falling, and to the right of (1,1) the graph is rising. The parabola is symmetrical across the vertical line that passes through the vertex, x = 1x.

### Zeros of a Quadratic

On the graph, the zeros are the xxx-values where the parabola touches the xxx-axis. Due to the shape of the parabola, it may cross through the xxx-axis twice, it may touch the xxx-axis once, or it may not touch the xxx-axis at all.

![[Pasted image 20261124003557.png|599]]

The parabola $y=x^2−2x+1$ touches the x-axis once, at the point (1,0). This means that the quadratic equation $x^2−2x+1=0$ has _one_ solution: x = 1.

The parabola $y=x^2−5x+4$ crosses through the xxx-axis twice, at the points (1,0) and (4,0). This means that the quadratic equation $x^2−5x+4=0$ has _two_ solutions: x = 1 and x = 4.

The parabola $y=x^2+2x+2$ never touches the x-axis, it is always above it. This means that the quadratic equation $x^2+2x+2=0$ 0 has _no_ solutions.

The zeros of a quadratic function can be found with the **quadratic formula**: The zeros of $f(x)=ax^2+bx+c$ occur at

$\boxed{x=\frac{−b±\sqrt{b^2−4ac}}{2a}}$

The **discriminant** $b^2−4ac$ can tell us how many zeros a quadratic function has:

- If $b^2−4ac>0$, then the equation $ax^2+bx+c=0$ has **two distinct solutions** in the real numbers.
- If $b2−4ac=0$, then the equation $ax^2+bx+c=0$ has **one solution** in the real numbers.
- If $b2−4ac<0$, then the equation $ax^2+bx+c=0$ has **no solutions** in the real numbers.

## Forms for a Quadratic Function

Quadratics are typically written in one of two forms. So far we have been using **standard form**, but two other forms, **vertex form** and **factored form**, can be more useful when graphing.

### Standard form of a quadratic

$\boxed{y=ax^2+bx+c}$

If a > 0 then the parabola opens upward, if a < 0 then the parabola opens downward.

The vertex occurs at $x=−\frac{b}{2a}$.

### Vertex form of a quadratic

$\boxed{y=a(x−h)^2+k}$ 

The vertex of this parabola is located at (h,k). 

The constant `a` stretches or shrinks the parabola. For example, the parabola $y=(x−1)^2+3$ and $y=2(x−1)^2+3$ both have the vertex (1,3), but the second parabola with a = 2 is narrower and steeper than the first parabola with a = 1.

As with parabolas in standard form, if a > 0 then the parabola opens upward and if a < 0 then the parabola opens downward. 

The advantage of vertex form is that you can read the coordinates of the vertex directly from the equation, without doing any calculation.

To convert a quadratic equation to vertex form, you can use a process called _completing the square_. To review completing the square, please see this tutorial on [Math Is Fun](https://www.mathsisfun.com/algebra/completing-square.html).

Essentially, for $f(x) = ax^2 + bx + c$, what we do is:
- Factor out the `a` = $a(x^2 +\frac{b}{a}x + \frac{c}{a})$
- Then, we add a zero like so = $a(x^2 +\frac{b}{a}x + (\frac{b}{2a})^2 - (\frac{b}{2a})^2 + \frac{c}{a})$. That's the part that's called completing the square
- Adding that extra term allows us to rewrite the formula like so = $a(x^2 + \frac{b}{a}x + (\frac{b}{2a})^2) - a(\frac{b}{2a})^2 + c$
- What's inside the first set of parentheses is what's known as a perfect square, which means that we can rewrite it as $a(x+\frac{b}{2a})^2 + c-\frac{b^2}{4a}$
- Finally, $a(x+\frac{b}{2a})^2 + \frac{4ac-b^2}{4a}$

It's not necessary to go over the entire proof every time to get to that final form, but rather, it's sufficient to remember that the value of x at the vertex is $\frac{-b}{2a}$, and y would be $\frac{4ac-b^2}{4a}$, so we always invert the sign of the `x` once we find the vertex

### Factored form of a quadratic

$\boxed{y=a(x−r)(x−s)}$

The x-intercepts of this parabola are located at (r,0) and (s,0).

As with vertex form, the constant `a` stretches or shrinks the parabola. For example, the parabola $y=(x−1)(x−2)$ and the parabola $y=3(x−1)(x−2)$ both have the same x-intercepts, (1,0) and (2,0). However, the second parabola with a = 3  is narrower and steeper than the first parabola with a = 1.

If a > 0 then the parabola opens upward and if a < 0 then the parabola opens downward.

The advantage of factored form is that you can read the xxx-intercepts directly from the equation, without doing any calculation.

## Finding a Quadratic Function

Recall that a linear function can be determined from two points. There is only one possible straight line that passes through any two given points.

However, there are more possibilities for the shape of a parabola. To determine a quadratic function, we need more information.

Two of the situations where we can determine a unique quadratic function are when we are given

- the vertex and another point on the parabola, or,
- the x-intercept(s) and another point on the parabola. 

### Finding a quadratic when given a vertex

Given the vertex (h,k), we can draw infinitely many different parabolas with the same vertex. The parabolas may open upward or downward, and have varying degrees of steepness.

We can plug the vertex coordinates(h,k) into vertex form $y=a(x−h)^2+k$. The unknown constant `a` determines the direction in which the parabola opens, and how much it is stretched.

If we know another point $(x_0,y_0)$ on the parabola besides the vertex, then we can substitute $(x,y)=(x_0,y_0)$ into the equation and solve for the constant a.

### Finding a quadratic when given x-intercepts

Given two x-intercepts (r,0) and (s,0), we can draw infinitely many different parabolas with those same x-intercepts. The parabolas may open upward or downward, and have varying degrees of steepness.

We can plug the x-coordinates of the x-intercepts into factored form $y=a(x−r)(x−s)$. The unknown constant `a` determines the direction in which the parabola opens, and how much it is stretched.

If we know another point $(x_0,y_0)$ on the parabola besides the x-intercepts, then we can substitute $(x,y)=(x_0,y_0)$ into the equation and solve for the constant `a`.

# A Collection of Functions
## Piecewise functions

A **piecewise function** is defined by different formulas on different parts of its domain.

Two common piecewise functions are the **absolute value function** and the **greatest integer function**.

### Absolute value function

$\boxed{\displaystyle|x| = \begin{cases} x, &\text{if } x \geq 0 \\ -x, &\text{if } x < 0\end{cases}}$

**Domain:** All real numbers R=(−∞,∞)

**Range:** All nonnegative real numbers, `[0,∞)`

![[Pasted image 20261207013618.png|492]]
## Greatest integer (floor) function

`[[x]]`open bracket, open bracket, x, close bracket, close bracket is the greatest integer less than or equal to xxx.

Let `n` be an integer. If n ≤ x < n + 1, then $\boxed{[[x]]=n}$.

**Domain:** All real numbers, R=(−∞,∞)

**Range:** All integers, Z

The greatest integer function is sometimes called the _floor function_, and sometimes denoted by floor(x)

![[Pasted image 20261207013633.png|487]]

## Root functions

A **root function** is any function of the form

$\boxed{f(x)=\sqrt[n]{x}=x^{1/n}}$

where n ≥ 2 is a positive integer.

The two most common root functions are the **square root** and **cube root**.

### Square root function

$\boxed{f(x)=\sqrt{x}=x^{1/2}}$

**Domain:** All nonnegative real numbers, `[0,∞)`

**Range:** All nonnegative real numbers, `[0,∞)`

![[Pasted image 20261207013645.png|500]]

### Cube root function

$\boxed{f(x)=\sqrt[3]{x}=xa^{1/3}}$

**Domain:** All real numbers R=(−∞,∞)

**Range:** All real numbers R=(−∞,∞)

![[Pasted image 20261207013658.png|538]]

## Exponential functions

An **exponential function** is any function of the form

$\boxed{f(x)=b^x}$

where b is a positive real number. The number b is called the **base** of the exponential function.

**Domain:** All real numbers R=(−∞,∞)

**Range:** All positive real numbers (0,∞)

Since $1^x=1$ for any value of x, we generally do not consider $1^x$ as an exponential function.

There are two main types of exponential functions, those where b > 1 where 0 < b < 1.

### Base greater than 1

When b > 1, the function $f(x)=b^x$ is increasing.

One example is $f(x)=e^x$, graphed below.

![[Pasted image 20261207013714.png|482]]

### Base less than 1

When 0 < b < 1, the function $f(x)=b^x$ is decreasing.

One example is $f(x)=(\frac{1}{2})^x$, graphed below.

![[Pasted image 20261207013735.png|476]]

Let f(x) and g(x) be two functions.

| Operation      | Formula                     | Explanation                                                                                              |
| -------------- | --------------------------- | -------------------------------------------------------------------------------------------------------- |
| Addition       | $(f+g)(x)=f(x)+g(x)$        | Find (f+g)(x) by adding the outputs of `f` and `g`.                                                      |
| Subtraction    | $(f−g)(x)=f(x)−g(x)$        | Find (f−g)(x) by subtracting the output of `g` from the output of `f`.                                   |
| Multiplication | $(f⋅g)(x)=f(x)⋅g(x)$        | Find (f⋅g)(x) by multiplying the outputs of `f` and `g`.                                                 |
| Division       | $(\frac{f}{g})(x)=f(x)g(x)$ | Find $(\frac{f}{g})(x)$ by dividing the output of `f` by the output of `g` (as long as g(x) is nonzero). |
| Composition    | $(f∘g)(x)=f(g(x))$          | Find (f∘g)(x) by plugging the output of `g` in as an input to `f`.                                       |
	
## Domain of combinations

### Addition, subtraction, multiplication, and division

The sum, difference, and product of two functions f(x) and g(x) is defined for all `x` where both f(x) and g(x) are defined.

Thus, the domain of (f+g)(x), (f−g)(x) and (f⋅g)(x) is the intersection of the domains of `f` and `g`.

The quotient $(\frac{f}{g})$(x) is defined when both f(x) and g(x) are defined **and** g(x)≠0.

The domain of $(\frac{f}{g})$(x) is the intersection of the domains of `f` and `g`, minus any numbers `x` where g(x)=0.

### Composition

The composition (f∘g)(x)=f(g(x)) is defined when `x` is in the domain of `g` **and** g(x) is in the domain of `f`.

Thus, the domain of (f∘g)(x) is the subset of the domain of `g` consisting of all `x` for which g(x) is in the domain of `f`.