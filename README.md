## Experiment No.6
## Development of Python Code Compatible with Multiple AI Tools 
  
### Name : SANTHOSH KUMAR A
### Register no: 212224230250 


### **1. Aim**

To write and implement Python code that integrates multiple AI tools to automate code generation, interact with APIs, compare outputs, identify bugs, optimize code, explain time and space complexity, generate unit tests, and analyse manual coding versus AI-assisted coding.

### **2. AI Tools Required**

1. ChatGPT – Python code generation and debugging.
2. Google Gemini – Alternative code generation and optimization.
3. GitHub Copilot – Code suggestions and automated completion.
4. Python 3 – Implementation and execution.
5. Jupyter Notebook / VS Code – Development environment.

### **3. Explanation**

The Persona Pattern is a prompt engineering technique in which an AI tool is assigned a specific role to generate responses according to the given requirements.

In this experiment, the AI tools are assigned the role of a professional Python programmer. Multiple AI tools are used to generate solutions for the same programming problem. Their outputs are compared based on correctness, code quality, efficiency, readability, and execution time.

The experiment follows these steps:

1. Assign a programmer persona to multiple AI tools.
2. Generate Python, C, and Java programs using AI tools.
3. Execute the generated programs.
4. Compare the outputs of different AI tools.
5. Identify bugs and optimize the generated code.
6. Analyse time and space complexity.
7. Generate and execute unit test cases.
8. Compare manual coding with AI-assisted coding.

### **4. Implementation**

**Problem Statement:** Create a Python program to find the largest number in a list using different AI-generated approaches and compare their performance.

**Step 1: Python Code**


def find_largest(numbers):    if not numbers:        raise ValueError("List cannot be empty")    largest = numbers[0]    for num in numbers:        if num > largest:            largest = num    return largestnumbers = [10, 25, 5, 40, 15]result = find_largest(numbers)print("Numbers:", numbers)print("Largest number:", result)


**Step 2: Alternative Python Code Using Built-in Function**


def find_largest(numbers):    if not numbers:        raise ValueError("List cannot be empty")    return max(numbers)numbers = [10, 25, 5, 40, 15]print("Largest number:", find_largest(numbers))


**Step 3: C Program**

```

#include <stdio.h>

int main() {
    int arr[] = {10, 25, 5, 40, 15};
    int n = 5;
    int largest = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] > largest) {
            largest = arr[i];
        }
    }

    printf("Largest number: %d\n", largest);

    return 0;
}

```

**Step 4: Java Program**

```

public class LargestNumber {
    public static void main(String[] args) {
        int[] arr = {10, 25, 5, 40, 15};
        int largest = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > largest) {
                largest = arr[i];
            }
        }

        System.out.println("Largest number: " + largest);
    }
}

```

### **5. Output**

**Python Output:**

```
Numbers: [10, 25, 5, 40, 15]
Largest number: 40
```

**C Output:**

```
Largest number: 40
```

**Java Output:**

```
Largest number: 40
```

### **6. Bug Identification and Optimization**

The following possible bugs were identified:

- Empty list may cause an indexing error.
- Incorrect initialization of the largest variable may produce wrong results.
- Incorrect loop conditions may skip elements.
- Incorrect data types may cause unexpected results.

**Optimization:**

- Used a single loop to find the largest element.
- Avoided unnecessary sorting.
- Added empty-list validation.
- Used Python's built-in `max()` function as an alternative approach.

### **7. Time and Space Complexity Analysis**

| Approach     | Time Complexity | Space Complexity |
| ------------ | --------------- | ---------------- |
| Python loop  | O(n)            | O(1)             |
| Python max() | O(n)            | O(1) auxiliary   |
| C loop       | O(n)            | O(1)             |
| Java loop    | O(n)            | O(1)             |

Here, `n` represents the number of elements in the input list or array.

### **8. Unit Testing**

The following test cases are used to verify the correctness of the Python program.

```
import unittestdef find_largest(numbers):    if not numbers:        raise ValueError("List cannot be empty")    return max(numbers)class TestLargestNumber(unittest.TestCase):    def test_positive_numbers(self):        self.assertEqual(find_largest([10, 20, 30]), 30)    def test_negative_numbers(self):        self.assertEqual(find_largest([-5, -2, -10]), -2)    def test_single_element(self):        self.assertEqual(find_largest([15]), 15)    def test_duplicate_numbers(self):        self.assertEqual(find_largest([5, 10, 10]), 10)    def test_empty_list(self):        with self.assertRaises(ValueError):            find_largest([])if __name__ == "__main__":    unittest.main()
```

**Expected Result:** All five test cases should pass.

### **9. Comparison of Manual Coding and AI-Assisted Coding**

| Criteria         | Manual Coding                  | AI-Assisted Coding           |
| ---------------- | ------------------------------ | ---------------------------- |
| Code generation  | Written manually               | Generated using AI           |
| Development time | Comparatively higher           | Comparatively lower          |
| Debugging        | Manual identification          | AI-assisted identification   |
| Optimization     | Requires programming knowledge | AI suggests improvements     |
| Code readability | Depends on programmer          | Can generate structured code |
| Testing          | Written manually               | AI can generate test cases   |
| Accuracy         | Depends on experience          | Requires verification        |

### **10. Code Quality Analysis**

The generated programs were analysed using the following criteria:

- **Correctness:** All three programming languages produced the expected largest number.
- **Readability:** The programs use simple loops and meaningful variable names.
- **Efficiency:** The programs use linear-time searching without sorting.
- **Maintainability:** The Python solution separates the logic into a reusable function.
- **Reliability:** Unit tests verify positive, negative, duplicate, single-element, and empty-list inputs.

AI-generated code can reduce development time, but the programmer must verify its correctness and security before using it.

### **11. Conclusion**

The experiment successfully demonstrated the use of multiple AI tools for automated code generation, debugging, optimization, complexity analysis, and unit test generation. Python, C, and Java programs were generated and executed to solve the same problem. Their outputs were compared, and their code quality was analysed.

The experiment also demonstrated that AI-assisted coding can reduce development time, improve productivity, and simplify debugging compared with manual coding. However, human verification is necessary to ensure accuracy and reliability.

### **12. Result**

**The corresponding prompt was executed successfully.** Programs were generated using AI-assisted techniques in Python, C, and Java. Their outputs were verified, bugs were analysed, optimizations were performed, and unit tests were generated successfully.
  
