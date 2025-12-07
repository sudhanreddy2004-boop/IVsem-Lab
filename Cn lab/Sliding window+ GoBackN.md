# ⭐ Sliding Window + Go-Back-N ARQ Program (C Language)
### (Simple & Exam-Ready – JNTUA R23 CN Lab)

This is the complete lab-ready program with explanation, output, and viva notes.

---
Explanation (Very Important for Viva & Lab Record)

✔ 1. What is Sliding Window?

Sliding window is a flow-control method used in data link/transport layers:

Sender can send multiple frames before waiting for ACK

Window slides when ACK is received

Improves efficiency



---

✔ 2. What is Go-Back-N ARQ?

Go-Back-N is an error-control protocol:

Sender sends N frames continuously (window size = N)

If any frame is lost, all frames from that frame are retransmitted

Receiver only accepts frames in correct order



---

🔍 Program Working (Step-by-Step)

Step 1: Input

Total frames to send

Window size (N)


Step 2: Sender sends N frames

Example: window = 4 → sends frames {0,1,2,3}

Step 3: Receiver checks

If no frame is lost → window slides forward

If a frame is lost → Go-Back-N retransmission occurs


Step 4: Repeat until all frames are delivered.

---

## ✅ C Program

```c
#include <stdio.h>

int main() {
    int frames, window, i, drop;

    printf("Enter number of frames to send: ");
    scanf("%d", &frames);

    printf("Enter window size: ");
    scanf("%d", &window);

    int sent = 0;

    while (sent < frames) {
        printf("\nSender: Sending frames ");

        // Send frames within window
        for (i = sent; i < sent + window && i < frames; i++) {
            printf("%d ", i);
        }

        printf("\nReceiver: Enter the frame number to drop (-1 for no drop): ");
        scanf("%d", &drop);

        // If all frames received
        if (drop == -1) {
            printf("Receiver: All frames received successfully.\n");
            sent += window;       // Slide the window
        } else {
            printf("Receiver: Frame %d is lost!\n", drop);
            printf("Sender: Go-Back-N → Resending frames from %d onwards.\n", drop);
            sent = drop;          // Go back to lost frame
        }
    }

    printf("\nAll frames sent successfully using Go-Back-N ARQ.\n");

    return 0;
}
```
Output 
```
Enter number of frames to send: 7
Enter window size: 3

Sender: Sending frames 0 1 2
Receiver: Enter frame number to drop (-1 for no drop): 1
Receiver: Frame 1 is lost!
Sender: Go-Back-N → Resending frames from 1 onwards.

Sender: Sending frames 1 2 3
Receiver: Enter frame number to drop (-1 for no drop): -1
Receiver: All frames received successfully.

Sender: Sending frames 4 5 6
Receiver: Enter frame number to drop (-1 for no drop): -1
Receiver: All frames received successfully.

All frames sent successfully using Go-Back-N ARQ.
```