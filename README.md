# p-17
/* WACP to demonstrate the difference between structure & union */
#include<stdio.h>
#include<string.h>
struct student_s
{
    int roll;
    float marks;
    char name[30];
};
union student_u
{
    int roll;
    float marks;
    char name[32];
};
int main()
{
    struct student_s s;
    union student_u u;
    s.roll=101;
    s.marks=88.5;
    strcpy(s.name,"Riya");
    printf("Structure values:\n");
    printf("roll=%d marks=%.1f name=%s\n",s.roll,s.marks,s.name);
    printf("size of structure=%zu\n",sizeof(s));
    u.roll=101;
    printf("Union after assigning roll=%d\n",u.roll);
    u.marks=88.5;
    printf("Union after assigning marks=%.1f (roll overwritten)\n",u.marks);
    strcpy(u.name,"Riya");
    printf("Union after assigning name=%s (marks overwritten)\n",u.name);
    printf("size of union=%zu\n",sizeof(u));
    return 0;
}
output:
Structure values:
roll=101 marks=88.5 name=Riya
size of structure=40
Union after assigning roll=101
Union after assigning marks=88.5 (roll overwritten)
Union after assigning name=Riya (marks overwritten)
size of union=32
