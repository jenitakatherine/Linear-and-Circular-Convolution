# EXP 1 : Linear and Circular Convolution

## AIM: 

 To perform Linear and Circular Convolution for two given sequence using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (Linear Convolution): 

~~~
// LINEAR CONVOLUTION 
clc; 
clear; 
x = [1 1 1 1]; 
h = [1 2 3 4]; 
m = length(x); 
n = length(h); 
a=0:1:m-1; 
b=0:1:n-1; 
subplot(3,1,1); 
plot2d3(a,x); 
xlabel('Time'); 
ylabel('Amplitude'); 
title('Graphical Representation of Input Signal X'); 
subplot(3,1,2); 
plot2d3(b,h); 
xlabel('Time'); 
ylabel('Amplitude'); 
title('Graphical Representation of Impulse Signal h'); 
for i = 1: n+m-1 conv_sum = 0; 
    for j = 1:i if (((i-j+1) <= n)&(j <=m)) conv_sum = conv_sum + x(j)*h(i-j+1); 
        end; 
    y(i) = conv_sum; 
 end; 
end; 
disp(y,'Convolution Sum using Direct Formula Method = ') 
subplot(3,1,3); 
plot2d3(y) 
title('Graphical Representation of output Signal y'); 
~~~

## PROGRAM (Circular Convolution): 
~~~
// LINEAR CONVOLUTION 
clc; 
clear; 
x = [1 1 1 1]; 
h = [1 2 3 4]; 
m = length(x); 
n = length(h); 
a=0:1:m-1; 
b=0:1:n-1; 
subplot(3,1,1); 
plot2d3(a,x); 
xlabel('Time'); 
ylabel('Amplitude'); 
title('Graphical Representation of Input Signal X'); 
subplot(3,1,2); 
plot2d3(b,h); 
xlabel('Time'); 
ylabel('Amplitude'); 
title('Graphical Representation of Impulse Signal h'); 
for i = 1: n+m-1 conv_sum = 0; 
    for j = 1:i if (((i-j+1) <= n)&(j <=m)) conv_sum = conv_sum + x(j)*h(i-j+1); 
        end; 
    y(i) = conv_sum; 
 end; 
end; 
disp(y,'Convolution Sum using Direct Formula Method = ') 
subplot(3,1,3); 
plot2d3(y) 
title('Graphical Representation of output Signal y'); 
~~~

## OUTPUT (Linear Convolution): 
<img width="1916" height="1007" alt="image" src="https://github.com/user-attachments/assets/4ae13468-29f8-4e94-8abe-6ecf8225339a" />

## OUTPUT (Circular Convolution): 
<img width="1912" height="1011" alt="image" src="https://github.com/user-attachments/assets/ad1edce7-e788-4fad-b8d8-9345e37b2f38" />

## RESULT: 
Thus, the linear convolution and circular convolution of the two given sequences were performed and its result was verified.
