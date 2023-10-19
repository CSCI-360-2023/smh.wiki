## Abuse Case Operations Contracts

### Abuse Case
| Name | accessData() |
| --- | --- |
| Use Case | Stolen Credentials |
| Precondition | Malicious user has logged in successfully. |
| Postcondition | System provides user data. |

| Name | alterData() |
| --- | --- |
| Use Case | Stolen Credentials |
| Precondition | Malicious user has accessed user data. |
| Postcondition | System changes data and confirms the alteration. |

### Abuse Case #2

| Name | purchaseTicket() |
| --- | --- |
| Use Case | Pin Required to Reuse Card Stored in Account |
| Precondition | Malicious user has logged in successfully. |
| Postcondition | System prompts for the PIN of the stored card. |

| Name | enterPIN() |
| --- | --- |
| Use Case | Pin Required to Reuse Card Stored in Account |
| Precondition | System has prompted for PIN. |
| Postcondition | If PIN is correct, system confirms ticket purchase. |