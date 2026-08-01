# 🔐 Password Strength Checker

A command-line password strength checker written in Python. It analyzes a password using multiple security rules and provides a strength rating along with suggestions for improvement.

## Features

* ✅ Minimum password length check (8+ characters)
* ✅ Strong password recommendation (12+ characters)
* ✅ Detects uppercase letters
* ✅ Detects lowercase letters
* ✅ Detects digits
* ✅ Detects special characters
* ✅ Detects spaces in passwords
* ✅ Detects common passwords using a wordlist
* ✅ Password strength scoring system
* ✅ Personalized improvement suggestions
* ✅ Colored terminal output with an ASCII-art banner

## Strength Levels

The password is evaluated and classified as:

* **Strong**
* **Medium**
* **Weak**
* **Very Weak**

A password that passes all security checks but is shorter than 12 characters is encouraged to use a longer length for a stronger security rating.

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

## Project Structure

```
password-strength-checker/
│
├── checker.py          # Main application
├── pass.txt            # List of common passwords
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Example Output

```
Length : ✅
Digit : ✅
Special characters : ✅
Lowercase : ✅
Uppercase : ✅
No space : ✅
Not a Common Password : ✅ 

Score = 7/7
Strength : Strong
```

## Future Improvements

* Password entropy estimation
* Detection of repeated characters
* Detection of keyboard sequences (e.g. `qwerty`, `123456`)
 * Integrate with larger leaked password datasets
* Password generation feature
* Export results to a report file

## Technologies Used

* Python 3
* pyfiglet
* termcolor
* string (Python Standard Library)

## License

This project is licensed under the MIT License.


## 👨‍💻 Author
Made with ❤️ by **JahanamV2**