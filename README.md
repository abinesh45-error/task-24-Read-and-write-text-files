# Task 24 – Python Text File Processing and Word Frequency Analysis

## 📌 Project Overview

This project demonstrates Python text file handling and word frequency analysis.

The main program reads a text file, counts the total number of lines and words, identifies the 10 most common words, and generates a report in a separate text file.

It also supports Tamil text using UTF-8 encoding.

## 🎯 Objectives

- Understand Python text file handling.
- Learn `read()`, `readline()`, `readlines()`, and `write()`.
- Use `with open()` for file operations.
- Understand UTF-8 encoding.
- Count lines and words in a text file.
- Find the 10 most common words.
- Generate a report using Python.
- Handle empty files and missing files with clear error messages.

## 🛠️ Technologies Used

- Python 3
- Google Colab / VS Code
- Collections Module
- File Handling

## 📖 Tasks Completed

### 1. Text File Handling Examples

Created four simple examples:

- `read()`: Reads the complete content of a file.
- `readline()`: Reads one line from a file.
- `readlines()`: Reads all lines and returns them as a list.
- `write()`: Writes content into a text file.

Each example includes a one-line comment explaining its purpose.

### 2. Main Program – Text File Analysis

Developed a Python program that:

- Reads a text file using UTF-8 encoding.
- Counts the total number of lines.
- Counts the total number of words.
- Identifies the 10 most common words.
- Generates a `report.txt` file containing the results.

### 3. Testing and Verification

Tested the program using a small three-line text file.

Manually verified:
- Total number of lines.
- Total number of words.
- Most common words.

Also tested the program using Tamil text to verify UTF-8 support.

### 4. Error Handling

Tested unusual inputs such as:
- Missing text file.
- Empty text file.

The program displays clear error messages when these situations occur.

## 📊 Sample Input

**sample.txt**

```text
Python is easy.
Python is powerful.
I love Python.
```

## 📈 Sample Output

**report.txt**

```text
TEXT FILE ANALYSIS REPORT

Total Lines: 3
Total Words: 9

Top 10 Most Common Words:
Python: 3
is: 2
easy: 1
powerful: 1
I: 1
love: 1
```

## 📁 Project Structure

```text
Task-24-Text-File-Processing/
│
├── file_handling_examples.py
├── text_analyzer.py
├── sample.txt
├── report.txt
├── README.md
│
└── Screenshots/
    ├── File_Handling_Examples.png
    ├── Program_Output.png
    ├── Report_File.png
    └── Tamil_Text_Test.png
```

## 🚀 How to Run

1. Install Python 3.
2. Clone or download this repository.
3. Open the project in VS Code.
4. Place `sample.txt` in the project folder.
5. Run the following command:

```bash
python text_analyzer.py
```

6. Check `report.txt` for the generated analysis.
7. Try another text file, including Tamil text.

## 👨‍💻 Author

**Abinesh T S**

B.Tech – Artificial Intelligence and Data Science

## 📌 Conclusion

This project helped me understand Python text file handling, UTF-8 encoding, word frequency analysis, and basic error handling. It also improved my practical programming skills through real-world text processing.
