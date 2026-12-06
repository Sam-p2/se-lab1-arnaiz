# AI Usage Log

## Prompt 1 — `average(grades)` Function
- **Tool:** GitHub Copilot Chat
- **Prompt:** `Write a Python function average(grades) that returns the average of a list of numbers.`
- **AI Output:** Copilot generated `return sum(grades) / len(grades)` without checking if the list was empty.
- **Verification:** I ran `python -m pytest` with `test_grades.py`. Two tests passed, but `test_empty_list` failed with `ZeroDivisionError: division by zero`.
- **Action Taken:** I added `if not grades: return 0` to handle empty lists and added a fourth unit test (`test_decimal_grades`).