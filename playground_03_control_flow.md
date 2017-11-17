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
x = 10
if (x < 0) %parenthesis are optional
    disp('smaller than zero') 
elseif (x == 0): % else if
    % commands can be written in the same line as long as they are separated by ;
    disp('zerooooooo'); display('oooooooooo');
else
    disp('bigger than', 0)
    print('I amm still within the else clause!')
end

print('They kicked me out of the clause :(')
```
