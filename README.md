
# Caesar Python
This project is a simple Python program that can encrypt and decrypt messages using the classical Caesar Cipher technique. 
The user chooses a shift key (1–26), enters a message, and the program outputs the converted text.

## Features

    - Encrypt plaintext into ciphertext
    - Decrypt ciphertext back to plaintext
    - User chooses the key
    - Automatically handles:
    - lowercase letters
    - non-letters (keeps them unchanged)
    - alphabet wrap-around (Z → A)

### How It Works

    The Caesar Cipher shifts each letter in the alphabet by a certain key number.

    Example:
    
    If key = 3

    A → D
    B → E
    X → A (wrap-around)
