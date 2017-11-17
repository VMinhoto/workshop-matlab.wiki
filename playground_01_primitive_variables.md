# Primitive Variables
## Numbers
Number type variables store numeric values. By default a numeric variable in **Matlab** is stored as a double.
```matlab

%Assigning a variable
aVariable=3;

%Assigning an int
anInt=int16(3);

%Matlab as in-built complex numbers
aComplex=3+5i;
anotherComplex=3+5j %Using i or j as the imaginary key is the same.

%Get real part of a complex number
realPart=real(aComplex);
%Get imaginary part of a complex number
imaginaryPart=imag(aComplex);

%Operations are done as a normal operations is a calculator

%Sum
5+3
%Subtraction
5-3
%Division
5/3
%Multiplication
5*3
%Power
5^3


```