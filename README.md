# Image Steganography using LSB Technique in C

This project hides secret data inside BMP images using the Least Significant Bit (LSB) technique.

---

## 🔹 Encoding

Command:
./a.out -e src.bmp secret.txt output.bmp

Explanation:
- src.bmp       → original image
- secret.txt    → file to hide
- output.bmp    → stego image (output)

Example:
./a.out -e beautiful.bmp secret.txt output.bmp

---

## 🔹 Decoding

Command:
./a.out -d output.bmp decoded.txt

Explanation:
- output.bmp    → stego image
- decoded.txt   → extracted secret file

Example:
./a.out -d output.bmp decoded.txt

---

## 🔧 Technology Used
- C Programming
- File Handling
- Bitwise Operations

---

## 👩‍💻 Author
Harshitha
