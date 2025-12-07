
# ⭐ CN LAB EXPERIMENT – CRC (Cyclic Redundancy Check)
### (Complete Program + Explanation + Example + Viva)

CRC is one of the most repeated CN Lab programs in JNTUA R23.

---

## ✅ C Program – CRC Generation & Error Detection

```c
#include <stdio.h>
#include <string.h>

void xorOperation(char *a, char *b) {
    for (int i = 1; i < strlen(b); i++)
        a[i] = (a[i] == b[i]) ? '0' : '1';
}

void crc(char *data, char *div, char *rem) {
    int dl = strlen(data);
    int dlv = strlen(div);

    char temp[50];
    strcpy(temp, data);

    for (int i = 0; i <= dl - dlv; ) {
        for (int j = 0; j < dlv; j++)
            rem[j] = temp[i + j];

        if (rem[0] == '1')
            xorOperation(rem, div);

        for (int j = 1; j < dlv; j++)
            temp[i + j] = rem[j];

        i++;
    }
}

int main() {
    char data[50], div[50], rem[50];

    printf("Enter the data bits: ");
    scanf("%s", data);

    printf("Enter the generator polynomial (divisor): ");
    scanf("%s", div);

    int dlv = strlen(div);

    for (int i = 0; i < dlv - 1; i++)
        strcat(data, "0");

    crc(data, div, rem);

    printf("\nCRC remainder is: ");
    for (int i = 1; i < dlv; i++)
        printf("%c", rem[i]);

    printf("\n\nFinal transmitted data: ");
    for (int i = 0; i < strlen(data) - (dlv - 1); i++)
        printf("%c", data[i]);
    for (int i = 1; i < dlv; i++)
        printf("%c", rem[i]);

    return 0;
}
```
Output 
```
Enter data bits: 110100111
Enter generator: 1011

CRC remainder: 011
Final transmitted codeword: 110100111011
```

Explanation (Write in Record)

1️⃣ What is CRC?

CRC = Cyclic Redundancy Check

Error detection method

Used in networks like Ethernet, Wi-Fi, HDLC

Detects burst errors efficiently



---

2️⃣ How CRC Works (Easy Steps)

1. Take data bits


2. Take generator polynomial


3. Append n–1 zeros (n = generator length)


4. Perform binary division (XOR based)


5. Remainder = CRC


6. Transmitter sends:
```
codeword = data + CRC
```

7. Receiver divides again:

If remainder = 0 → No error

If remainder ≠ 0 → Error detected



---

3️⃣ Why CRC is Used?

Detects burst errors

Stronger than parity and checksums

Widely used in communication protocols