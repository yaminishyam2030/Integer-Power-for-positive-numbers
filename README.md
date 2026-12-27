# Integer-Power-for-positive-numbers


C PROGRAM:
```c
#include<studio.h>
int main()
{
int exponent,expo,base,power=1;
printf("Enter base, exponent:");
scanf("%d %d",&base,&exponent);
expo=exponent;
if(exponent>0){
while(exponent!=0){
power=power*base;
exponent--;
}
}
printf("%d",power);
return 0;
}
```