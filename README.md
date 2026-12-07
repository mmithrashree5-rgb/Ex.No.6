# Ex.No.6 AI-Assisted Programming and Debugging

# Date:07-12-2026
# Register no:212225060154
#Name : MITHRASHREE U

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

## 1. AIM

To use AI tools for generating Python, C, and Java programs, identify and correct errors, optimize code, analyze time and space complexity, generate unit test cases, and compare manual coding with AI-assisted coding.

## 2. OBJECTIVE

To understand how AI tools assist programmers in developing software applications through effective prompt design, code generation, debugging, testing, and code quality analysis.

## 3. AI TOOLS AND SOFTWARE REQUIRED

**AI Tools:**
- FLAN-T5
- GPT-2
- ChatGPT

**Software:**
- Python 3.x
- C Compiler
- Java JDK
- Google Colab / VS Code
- Hugging Face Transformers
- PyTorch

## PROBLEM STATEMENT

**Project Title: Student Performance Analysis System**

Develop a program to calculate the average marks of a student in five subjects and assign a grade based on the average.

**Requirements:**

1. Accept marks for five subjects.
2. Validate marks between 0 and 100.
3. Calculate the total and average.
4. Assign grades based on the average.
5. Display the total, average, and grade.

**Grade Calculation:**

| Average Marks | Grade |
|---|---|
| 90–100 | A |
| 75–89.99 | B |
| 50–74.99 | C |
| Below 50 | F |

## PROMPT DESIGN USING AI

The following prompts are used to generate and improve the program.

**Prompt 1 – Basic Prompt**

"Write a Python program to calculate the average of five subject marks and display the student's grade."

**Prompt 2 – Specific Prompt**

"Create a Python program that accepts five subject marks, calculates the average, and assigns grades according to the given grading system."

**Prompt 3 – Debugging Prompt**

"Analyze the generated program, identify logical errors, validate marks between 0 and 100, and correct the errors."

**Prompt 4 – Optimization Prompt**

"Improve the program readability, avoid unnecessary operations, and explain its time and space complexity."

**Prompt 5 – Testing Prompt**

"Generate unit test cases for valid marks, invalid marks, boundary values, and different grade conditions."

## COMPARISON OF AI MODELS

Two AI models are selected for generating responses.

| Feature | FLAN-T5 | GPT-2 |
|---|---|---|
| Model type | Encoder-decoder | Decoder-only |
| Main purpose | Instruction-based text generation | Text generation |
| Input | Text prompt | Text prompt |
| Output | Generated text | Generated text |
| Application | Question answering and instructions | Text completion and generation |

**Observation:** Both models can generate text based on the same programming prompt, but their responses may differ in structure, clarity, and correctness.

## PYTHON PROGRAM

**AI-generated Python implementation:**

```python
marks = []

for i in range(5):
    mark = float(input("Enter subject mark: "))

    if mark < 0 or mark > 100:
        print("Invalid mark. Enter between 0 and 100.")
        break

    marks.append(mark)

if len(marks) == 5:
    total = sum(marks)
    average = total / 5

    if average >= 90:
        grade = "A"
    elif average >= 75:
        grade = "B"
    elif average >= 50:
        grade = "C"
    else:
        grade = "F"

    print("Total Marks:", total)
    print("Average:", average)
    print("Grade:", grade)
```

**Sample Input:**

```text
Enter subject mark: 95
Enter subject mark: 90
Enter subject mark: 85
Enter subject mark: 92
Enter subject mark: 88
```

**Sample Output:**

```text
Total Marks: 450.0
Average: 90.0
Grade: A
```

## C PROGRAM

**AI-generated C implementation:**

```c
#include <stdio.h>

int main() {
    float marks[5], total = 0, average;
    char grade;

    for (int i = 0; i < 5; i++) {
        printf("Enter subject mark: ");
        scanf("%f", &marks[i]);

        if (marks[i] < 0 || marks[i] > 100) {
            printf("Invalid mark\n");
            return 0;
        }

        total += marks[i];
    }

    average = total / 5;

    if (average >= 90)
        grade = 'A';
    else if (average >= 75)
        grade = 'B';
    else if (average >= 50)
        grade = 'C';
    else
        grade = 'F';

    printf("Total Marks: %.2f\n", total);
    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", grade);

    return 0;
}
```

**Sample Output:**

```text
Total Marks: 450.00
Average: 90.00
Grade: A
```

## JAVA PROGRAM

**AI-generated Java implementation:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double total = 0;

        for (int i = 1; i <= 5; i++) {
            System.out.print("Enter subject mark: ");
            double mark = sc.nextDouble();

            if (mark < 0 || mark > 100) {
                System.out.println("Invalid mark");
                sc.close();
                return;
            }

            total += mark;
        }

        double average = total / 5;
        char grade;

        if (average >= 90)
            grade = 'A';
        else if (average >= 75)
            grade = 'B';
        else if (average >= 50)
            grade = 'C';
        else
            grade = 'F';

        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + grade);

        sc.close();
    }
}
```

**Sample Output:**

```text
Total Marks: 450.0
Average: 90.0
Grade: A
```

## BUG IDENTIFICATION AND DEBUGGING

During code analysis, the following possible errors were identified.

| Bug | Reason | Solution |
|---|---|---|
| Negative marks accepted | No validation | Add range checking |
| Marks above 100 accepted | Missing upper limit | Check mark <= 100 |
| Incorrect grade | Wrong condition order | Use descending grade conditions |
| Incorrect average | Wrong divisor | Divide total by five |
| Incomplete input | Fewer than five marks entered | Stop and display an error |

**Debugging Prompt:**

"Check the student performance program for invalid marks, incorrect grade conditions, and calculation errors. Correct the code and explain the changes."

**Debugging Result:** Input validation and correct grade conditions were included to improve program reliability.

## CODE OPTIMIZATION

The programs were improved by:

1. Using loops to avoid repeated statements.
2. Using variables to store total and average.
3. Applying simple conditional statements for grading.
4. Validating inputs before calculating the result.
5. Avoiding unnecessary calculations.

## TIME AND SPACE COMPLEXITY

| Programming Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(1) | O(1) |
| C | O(1) | O(1) |
| Java | O(1) | O(1) |

**Explanation:**

- Time Complexity: O(1), because the program processes exactly five subject marks.
- Space Complexity: O(1), because only a fixed number of variables and five mark values are stored.

## UNIT TEST CASES

| Test Case | Input Marks | Expected Result |
|---|---|---|
| 1 | 95, 90, 85, 92, 88 | Grade A |
| 2 | 80, 75, 78, 82, 80 | Grade B |
| 3 | 60, 55, 65, 70, 60 | Grade C |
| 4 | 30, 35, 40, 45, 40 | Grade F |
| 5 | 100, 100, 100, 100, 100 | Grade A |
| 6 | 110, 80, 70, 60, 90 | Invalid mark |
| 7 | -10, 80, 70, 60, 90 | Invalid mark |
| 8 | 89, 89, 89, 89, 89 | Grade B |

## MANUAL CODING VS AI-ASSISTED CODING

| Manual Coding | AI-Assisted Coding |
|---|---|
| Programmer writes code independently | AI generates initial code |
| Errors are found manually | AI helps identify possible errors |
| Testing requires manual planning | AI suggests test cases |
| Requires knowledge of syntax | Provides syntax suggestions |
| Takes more initial development effort | Can reduce initial development effort |
| Improves independent problem-solving | Supports learning and productivity |

## CODE QUALITY ANALYSIS

| Quality Factor | Analysis |
|---|---|
| Correctness | Calculates total, average, and grade |
| Readability | Uses simple variable names and conditions |
| Reliability | Validates the input marks |
| Efficiency | Uses a fixed number of operations |
| Maintainability | Easy to modify grade conditions |
| Testing | Includes normal and boundary test cases |



## CONCLUSION

This experiment provided practical knowledge of using AI tools for programming and debugging. It demonstrated how effective prompts can help generate code, identify bugs, optimize programs, explain complexity, and create unit tests. The comparison between manual coding and AI-assisted coding showed that AI can improve development productivity while human verification remains essential.

## RESULT

Thus, programs for student performance analysis were developed in Python, C, and Java with AI assistance. The programs were analyzed, debugged, and tested using different input values, and their code quality was evaluated successfully.

