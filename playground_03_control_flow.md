# Control Flow
Decision making
* if

Loops
* for
* while
## If
Decision structures evaluate multiple expressions which produce TRUE or FALSE as outcome. You need to determine which action to take and which statements to execute if outcome is TRUE or FALSE otherwise.

<p align="center">
<img align="center" src="https://www.tutorialspoint.com/matlab/images/decision_making.jpg">
</p>

``` matlab
if (x < 0) %parenthesis are optional
    disp('smaller than zero') 
elseif (x == 0) % else if
    % commands can be written in the same line as long as they are separated by ;
    disp('zerooooooo'); disp('oooooooooo');
else
    disp('bigger than'); disp(0);
    disp('I am still within the else clause!')
end

disp('They kicked me out of the clause :(')
```
Predict the outcome of this block of code and then test it in **Matlab** :)
## For
A `for` loop statement allows us to execute a statement or group of statements multiple times, usually a fixed number of times.
<p align="center">
<img align="center" src="https://www.tutorialspoint.com/matlab/images/loop_architecture.jpg">
</p>
