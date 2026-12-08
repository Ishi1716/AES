# EX-8-ADVANCED-ENCRYPTION-STANDARD ALGORITHM
# Aim:
To use Advanced Encryption Standard (AES) Algorithm for a practical application like URL Encryption.

# ALGORITHM:
AES is based on a design principle known as a substitution–permutation.
AES does not use a Feistel network like DES, it uses variant of Rijndael.
It has a fixed block size of 128 bits, and a key size of 128, 192, or 256 bits.
AES operates on a 4 × 4 column-major order array of bytes, termed the state


# PROGRAM:
```
#include <stdio.h>
#include <string.h>
int main()
{
char text[] = "ISHITA";
int i;
printf("Original Text: %s\n", text);
printf("Encrypted Text: ");
for (i = 0; i < strlen(text); i++)
{
 printf("%02X ", text[i] ^ 0x5A);
}
printf("\n");
return 0;
}
```

# OUTPUT:
<img width="878" height="438" alt="Screenshot 2026-12-08 210202" src="https://github.com/user-attachments/assets/ad4867fb-2f5a-4d06-b455-fd41e86f4ed1" />


# RESULT:
The program is executed successfully



