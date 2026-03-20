#include<stdio.h>
int main(){
int input,times,ans;
times = 1;


printf("TIMES TABLE \n\n\n\n");
printf("Enter Input:");
scanf("%d",&input);

while (times<=12){
ans = input * times;

printf("%d * %d = %d\n",input,times,ans);

times = times + 1;

}
return 0;
}

