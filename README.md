#include <stdio.h>

void problem1_positive_number(void) {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n > 0) {
        printf("Positive Number\n");
    }
}

void problem2_voting_eligibility(void) {
    int age;
    printf("Enter age: ");
    scanf("%d", &age);
    if (age >= 18) {
        printf("Eligible to Vote\n");
    }
}

void problem3_multiple_of_5(void) {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n % 5 == 0) {
        printf("Multiple of 5\n");
    }
}

void problem4_employee_bonus(void) {
    int exp;
    float salary;
    printf("Enter years of experience and basic salary: ");
    scanf("%d %f", &exp, &salary);
    if (exp > 5 && salary > 25000.0f) {
        printf("Eligible for Special Bonus\n");
    }
}

void problem5_even_or_odd(void) {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n % 2 == 0) {
        printf("Even Number\n");
    } else {
        printf("Odd Number\n");
    }
}

void problem6_largest_of_two(void) {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    if (a > b) {
        printf("Largest = %d\n", a);
    } else if (b > a) {
        printf("Largest = %d\n", b);
    } else {
        printf("Both numbers are equal\n");
    }
}

void problem7_pass_or_fail(void) {
    float marks;
    printf("Enter marks: ");
    scanf("%f", &marks);
    if (marks >= 40.0f) {
        printf("Pass\n");
    } else {
        printf("Fail\n");
    }
}

void problem8_divisibility_checker(void) {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n % 3 == 0 && n % 5 == 0) {
        printf("Divisible by both 3 and 5\n");
    } else if (n % 3 == 0) {
        printf("Divisible by 3 only\n");
    } else if (n % 5 == 0) {
        printf("Divisible by 5 only\n");
    } else {
        printf("Not divisible by both 3 and 5\n");
    }
}

void problem9_atm_withdrawal_eligibility(void) {
    double balance;
    int amount;
    printf("Enter account balance and withdrawal amount: ");
    scanf("%lf %d", &balance, &amount);
    if (amount > 0 && amount <= balance && amount % 100 == 0) {
        printf("Withdrawal Allowed\n");
    } else {
        printf("Invalid Withdrawal\n");
    }
}

void problem10_student_grade(void) {
    float marks;
    printf("Enter marks: ");
    scanf("%f", &marks);
    if (marks >= 90.0f && marks <= 100.0f) {
        printf("Grade A\n");
    } else if (marks >= 80.0f && marks < 90.0f) {
        printf("Grade B\n");
    } else if (marks >= 70.0f && marks < 80.0f) {
        printf("Grade C\n");
    } else if (marks >= 60.0f && marks < 70.0f) {
        printf("Grade D\n");
    } else if (marks >= 40.0f && marks < 60.0f) {
        printf("Grade E\n");
    } else {
        printf("Fail\n");
    }
}

void problem11_largest_of_three(void) {
    int a, b, c;
    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);
    if (a == b && b == c) {
        printf("All are Equal\n");
    } else if (a >= b && a >= c) {
        printf("Largest = %d\n", a);
    } else if (b >= a && b >= c) {
        printf("Largest = %d\n", b);
    } else {
        printf("Largest = %d\n", c);
    }
}

void problem12_electricity_bill(void) {
    int units;
    double rate, bill;
    printf("Enter units: ");
    scanf("%d", &units);

    if (units <= 100) {
        rate = 1.50;
    } else if (units <= 200) {
        rate = 2.50;
    } else if (units <= 300) {
        rate = 4.00;
    } else {
        rate = 5.00;
    }

    bill = units * rate;
    printf("Bill Amount = %.2lf\n", bill);
}

void problem13_salary_category(void) {
    double salary;
    printf("Enter monthly salary: ");
    scanf("%lf", &salary);

    if (salary < 15000.0) {
        printf("Low Income\n");
    } else if (salary <= 30000.0) {
        printf("Middle Income\n");
    } else if (salary <= 60000.0) {
        printf("Upper Middle Income\n");
    } else {
        printf("High Income\n");
    }
}

void problem14_simple_calculator_if(void) {
    double a, b;
    char op;
    printf("Enter first number: ");
    scanf("%lf", &a);
    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &op);
    printf("Enter second number: ");
    scanf("%lf", &b);

    if (op == '+') {
        printf("Result = %.2lf\n", a + b);
    } else if (op == '-') {
        printf("Result = %.2lf\n", a - b);
    } else if (op == '*') {
        printf("Result = %.2lf\n", a * b);
    } else if (op == '/') {
        if (b != 0.0) {
            printf("Result = %.2lf\n", a / b);
        } else {
            printf("Error: Division by zero is not allowed\n");
        }
    } else {
        printf("Invalid operator\n");
    }
}

void problem15_college_admission(void) {
    int math, phy, chem, total;
    printf("Enter Mathematics, Physics, and Chemistry marks: ");
    scanf("%d %d %d", &math, &phy, &chem);
    total = math + phy + chem;

    if (math >= 60 && phy >= 50 && chem >= 50 && total >= 180) {
        printf("Eligible for Admission\n");
    } else {
        printf("Not Eligible for Admission\n");
    }
}

void problem16_login_authentication(void) {
    int user_id, pin;
    printf("Enter User ID: ");
    scanf("%d", &user_id);
    printf("Enter PIN: ");
    scanf("%d", &pin);

    if (user_id == 1001 && pin == 1234) {
        printf("Login Successful\n");
    } else {
        printf("Invalid Login\n");
    }
}

void problem17_triangle_validity_classification(void) {
    int a, b, c;
    printf("Enter three angles of a triangle: ");
    scanf("%d %d %d", &a, &b, &c);

    if (a > 0 && b > 0 && c > 0 && (a + b + c == 180)) {
        printf("Valid Triangle\n");
        if (a == b && b == c) {
            printf("Equilateral\n");
        } else if (a == b || b == c || a == c) {
            printf("Isosceles\n");
        } else {
            printf("Scalene\n");
        }
    } else {
        printf("Invalid Triangle\n");
    }
}

void problem18_menu_driven_calculator(void) {
    int choice;
    double a, b;
    printf("1. Addition\n2. Subtraction\n3. Multiplication\n4. Division\nEnter your choice: ");
    scanf("%d", &choice);
    printf("Enter two numbers: ");
    scanf("%lf %lf", &a, &b);

    switch (choice) {
        case 1:
            printf("Result = %.2lf\n", a + b);
            break;
        case 2:
            printf("Result = %.2lf\n", a - b);
            break;
        case 3:
            printf("Result = %.2lf\n", a * b);
            break;
        case 4:
            if (b != 0.0) {
                printf("Result = %.2lf\n", a / b);
            } else {
                printf("Error: Division by zero\n");
            }
            break;
        default:
            printf("Invalid choice\n");
    }
}

void problem19_day_of_week(void) {
    int day;
    printf("Enter a number (1 to 7): ");
    scanf("%d", &day);

    switch (day) {
        case 1: printf("Monday\n"); break;
        case 2: printf("Tuesday\n"); break;
        case 3: printf("Wednesday\n"); break;
        case 4: printf("Thursday\n"); break;
        case 5: printf("Friday\n"); break;
        case 6: printf("Saturday\n"); break;
        case 7: printf("Sunday\n"); break;
        default: printf("Invalid day number\n");
    }
}

void problem20_unit_converter(void) {
    int choice;
    double val;
    printf("1. Kilometres to Metres\n2. Metres to Centimetres\n3. Kilograms to Grams\n4. Rupees to Paise\nEnter your choice: ");
    scanf("%d", &choice);
    printf("Enter value: ");
    scanf("%lf", &val);

    switch (choice) {
        case 1:
            printf("Metres = %.2lf\n", val * 1000.0);
            break;
        case 2:
            printf("Centimetres = %.2lf\n", val * 100.0);
            break;
        case 3:
            printf("Grams = %.2lf\n", val * 1000.0);
            break;
        case 4:
            printf("Paise = %.2lf\n", val * 100.0);
            break;
        default:
            printf("Invalid choice\n");
    }
}

void problem21_leap_year(void) {
    int year;
    printf("Enter a year: ");
    scanf("%d", &year);

    if (year % 400 == 0) {
        printf("Leap year\n");
    } else if (year % 100 == 0) {
        printf("Not a leap year\n");
    } else if (year % 4 == 0) {
        printf("Leap year\n");
    } else {
        printf("Not a leap year\n");
    }
}

void problem22_electricity_connection_type(void) {
    int units;
    char type;
    double bill = 0.0;
    printf("Enter units consumed: ");
    scanf("%d", &units);
    printf("Enter connection type (D for Domestic, C for Commercial): ");
    scanf(" %c", &type);

    if (type == 'D' || type == 'd') {
        if (units <= 100) {
            bill = units * 2.0;
        } else {
            bill = units * 4.0;
        }
        printf("Bill Amount = %.2lf\n", bill);
    } else if (type == 'C' || type == 'c') {
        if (units <= 100) {
            bill = units * 5.0;
        } else {
            bill = units * 8.0;
        }
        printf("Bill Amount = %.2lf\n", bill);
    } else {
        printf("Invalid connection type\n");
    }
}

void problem23_ticket_pricing(void) {
    int age;
    char category;
    int price = 0;

    printf("Enter age: ");
    scanf("%d", &age);
    printf("Enter ticket category (N for Normal, P for Premium): ");
    scanf(" %c", &category);

    if (age < 5) {
        price = 0;
    } else if (age >= 5 && age <= 12) {
        price = 50;
    } else if (age >= 13 && age <= 59) {
        price = 100;
    } else {
        price = 60;
    }

    if (category == 'P' || category == 'p') {
        price += 50;
    }

    printf("Ticket Price = %d\n", price);
}

void problem24_vowel_consonant_case(void) {
    char ch;
    printf("Enter a letter: ");
    scanf(" %c", &ch);

    if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
        ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U') {
        printf("Vowel\n");
    } else if ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) {
        printf("Consonant\n");
    } else {
        printf("Not an alphabet letter\n");
    }

    if (ch >= 'A' && ch <= 'Z') {
        printf("Uppercase letter\n");
    } else if (ch >= 'a' && ch <= 'z') {
        printf("Lowercase letter\n");
    }
}

void problem25_discount_calculator(void) {
    double amount, discount = 0.0, payable;
    printf("Enter amount: ");
    scanf("%lf", &amount);

    if (amount >= 10000.0) {
        discount = amount * 0.20;
    } else if (amount >= 5000.0 && amount < 10000.0) {
        discount = amount * 0.15;
    } else if (amount >= 1000.0 && amount < 5000.0) {
        discount = amount * 0.10;
    } else {
        discount = 0.0;
    }

    payable = amount - discount;
    printf("Discount = %.2lf\n", discount);
    printf("Payable Amount = %.2lf\n", payable);
}

int main(void) {
    problem1_positive_number();
    problem2_voting_eligibility();
    problem3_multiple_of_5();
    problem4_employee_bonus();
    problem5_even_or_odd();
    problem6_largest_of_two();
    problem7_pass_or_fail();
    problem8_divisibility_checker();
    problem9_atm_withdrawal_eligibility();
    problem10_student_grade();
    problem11_largest_of_three();
    problem12_electricity_bill();
    problem13_salary_category();
    problem14_simple_calculator_if();
    problem15_college_admission();
    problem16_login_authentication();
    problem17_triangle_validity_classification();
    problem18_menu_driven_calculator();
    problem19_day_of_week();
    problem20_unit_converter();
    problem21_leap_year();
    problem22_electricity_connection_type();
    problem23_ticket_pricing();
    problem24_vowel_consonant_case();
    problem25_discount_calculator();
    return 0;
}
