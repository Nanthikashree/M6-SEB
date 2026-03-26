# M6-SEB
AIM:
Create a structure for student and read the regno,name,no.of.present in the month of jun, july, aug and sep and check the eligibility for writing the examination and display the details using function(Passing structure to a function by reference(address)?

(Total working days=84(no.of.working days jun=21, july=21, aug=21, sep=21) above >=75 percentage eligibility is "yes" otherwise "no". No.of.working days in a month should be less than equal to 21).
For example:

Input	Result
1
arun
17
18
19
20
Reg.no:1
Name:arun
Total.No.of.present days:74
Attendence:88.10
eligibility:yes
PROGRAM:
```
#include <stdio.h>

// Structure definition
struct student {
    int regno;
    char name[50];
    int jun, july, aug, sep;
    int total_present;
    float attendance;
};

// Function declaration
void checkEligibility(struct student *s);

int main() {
    struct student s;

    // Input
    scanf("%d", &s.regno);
    scanf("%s", s.name);
    scanf("%d", &s.jun);
    scanf("%d", &s.july);
    scanf("%d", &s.aug);
    scanf("%d", &s.sep);

    // Function call (pass by reference)
    checkEligibility(&s);

    return 0;
}

// Function definition
void checkEligibility(struct student *s) {
    int total_working_days = 84;

    // Calculate total present days
    s->total_present = s->jun + s->july + s->aug + s->sep;

    // Calculate attendance percentage
    s->attendance = (s->total_present / (float)total_working_days) * 100;

    // Display details
    printf("Reg.no:%d\n", s->regno);
    printf("Name:%s\n", s->name);
    printf("Total.No.of.present days:%d\n", s->total_present);
    printf("Attendence:%.2f\n", s->attendance);

    // Eligibility check
    if (s->attendance >= 75)
        printf("eligibility:yes");
    else
        printf("eligibility:no");
}
```
OUTPUT:
<img width="778" height="601" alt="image" src="https://github.com/user-attachments/assets/7d73a30e-05f5-492a-b3e8-d04e05f25c68" />
REUSLT:
Thus the code run successfully!
