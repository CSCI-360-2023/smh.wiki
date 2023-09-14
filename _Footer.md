# Business Vision
**Purpose:** Creating a mobile application that will be used as a ticketing system for all the College of Charleston events. This system will allow users to purchase and post College of Charleston events. 

**Overview:** Implement software (to be determined) for College of Charleston events that interact with a database.

**Technical requirements:**
* Must be built using the Java (or equivalent) object oriented language.  
* Must include unit tests for each applicable methods. 

**Must Have’s (MVP):**
* Secure login  
  *  Unique username 
  * Password must be 15 characters and include lower case letter, upper case letter, number, and special character 

* Functions of the system
  * Allow users to search for events 
  * Allow users to purchase tickets for events, if they are available 
  * Mock process payment 
  * Display message of payment success 
  * Update ticket inventory 

**Stretch goals:**
* Add purchased tickets event date/time and info to the user's Google Calendar  
* Allow users to choose their seats (if seated event) 
* Update seat map 

**Summary**
1. Register user: cofc email: username, password | cofc student involved
2. Log-in use case: username, password | backend, user involved
3. Find an event: User searches for an event: location, duration of the event, number of tickets available
4. Paying for event: payment available: cougar card, debits, credit card | enter card information and submit payment
5. Event cancelation: cancel, submit 
6. Updating ticket availability
7. Contact us: issues including payment not going through, event canceled/refund,  change of time and location
8. Manage profile: picture, contact info

# Fully Dressed Use Cases
## Case 1
| Use Case Name: | Checking Availability |
| --- | --- |
| Scope: | The system is under design |
| Level: | “User - Goal” or subfunction |
| Stakeholders and Interest: | People trying to find how many tickets are left |
| Primary Actor:  | Any person trying to get tickets for a CofC event |
| Preconditions: | There must be tickets available for people to buy for the event |
| Success Guarantee: | If they have bought a ticket, then the counter of how many available tickets must go down |
| Main Success Guarantee: | Searching for a CofC event, visually showing the amount of tickets left, if available allow them to buy the ticket |
| Extensions:  | A failure would involve when people are buying the ticket, the availability counter is not updating |
| Special Requirements: | Adding a timer for sales, showing how many tickets are left without clicking on the event, and pictures for the background of the event so that it has more appeal to the users. |
| Technology and Data Variations List: | Use PayPal to buy the tickets, Using Apple Pay instead of manually typing the numbers on the user’s card |
| Frequency of Occurrence: | Could be nearly continuous |
| Miscellaneous: | Open Issues (None at the moment, will update per project) |

## Case 2
| Use Case Name: | Purchase ticket |
| --- | --- |
| Scope: | The system is under design |
| Level: | “User - Goal” or subfunction |
| Stakeholders and Interest: | People trying to purchase tickets for a CofC event |
| Primary Actor:  | Any person trying to purchase tickets for a CofC event |
| Preconditions: | The person must have a cougar card, debit card, credit card, PayPal account, or Apple Pay to purchase tickets. |
| Success Guarantee: | If they have bought the ticket then the screen will display a receipt |
| Main Success Guarantee: | The user will have the receipt of the purchased ticket saved on their in-app account
| Extensions:  | A failure would involve the transaction not going through due to insufficient funds or a program error |
| Special Requirements: | Adding a timer for sales, having the user select the number of tickets they are purchasing, and having the user enter their email and phone number while purchasing |
| Technology and Data Variations List: | Use PayPal to buy the tickets, Using Apple Pay instead of manually typing the numbers on the user’s card, and using CofC ID to get access to free tickets |
| Frequency of Occurrence: | Could be nearly continuous |
| Miscellaneous: | Open Issues (None at the moment, will update per project) |

# Domain Model

# Supplementary Specification

# Glossary