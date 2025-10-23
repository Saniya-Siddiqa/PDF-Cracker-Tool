📘 Overview

The PDF Cracker Tool is a Python-based project designed to decrypt password-protected PDF files using a brute-force or wordlist-based approach. It helps in testing the strength of PDF passwords for ethical cybersecurity and forensic learning purposes.

⚙️ Features

Attempts to unlock PDFs using a wordlist or generated passwords.

Supports multithreading to speed up the cracking process.

Displays progress using the tqdm progress bar.

Stops automatically when the correct password is found.

🧠 How It Works

Loads a list of possible passwords (either from a wordlist or generated dynamically).

Tries each password using the pikepdf library.

If successful, displays the correct password.

Utilizes multithreading to test multiple passwords simultaneously.

🚀 Usage

Run the script from the terminal:

python pdf_cracker.py <pdf_file> --wordlist <wordlist.txt>


or to generate passwords automatically:

python pdf_cracker.py <pdf_file> --generate --min_length 1 --max_length 3

🧩 Requirements

Install required libraries before running:

pip install pikepdf tqdm
