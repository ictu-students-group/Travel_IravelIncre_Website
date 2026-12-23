# Incredible Travel Agency

## Website Travel Agency Project
### Use Case Specification: Book A Flight
**Version <1.0>**

---

| **Website Travel Agency Project** | **Version:** `<1.0>` |
| :--- | :--- |
| Use Case Specification: Book a flight | **Date:** 09/10/2021 |
| Zaker Mark | |

---

## Revision History

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 09/10/2021 | 1.0 | The draft of book a flight use case specification | Zaker Mark |
| | | | |

---

## Table of Contents

1. [Brief Description](#1-brief-description)
2. [Flow of Events](#2-flow-of-events)
   - [2.1 Basic Flow](#21-basic-flow)
   - [2.2 Alternative Flows](#22-alternative-flows)
3. [Special Requirements](#3-special-requirements)
4. [PreConditions](#4-preconditions)
5. [PostConditions](#5-postconditions)
6. [Extension Points](#6-extension-points)
7. [Context diagram](#7-context-diagram)
8. [Activity diagram](#8-activity-diagram)
9. [State machine diagrams](#9-state-machine-diagrams) *(không có nội dung trong tài liệu gốc)*
10. [Scenarios](#10-scenarios) *(không có nội dung trong tài liệu gốc)*

---

# Use Case Specification: Book a flight – UC#1

## 1. Brief Description

- Any of: traveller to book a plane ticket to travelling or other reason.

---

## 2. Flow of Events

### 2.1 Basic Flow

- **B1.** Traveler enters the site’s URL.
- **B2.** System displays the home page
- **B3.** Traveler enters the following:
  - Departure airport, date, time
  - Arrival airport, date, time
  - Number of traveling adults and children
  - Traveler selects “Search flights.”
- **B4.** System displays outbound flights sorted by price.
- **B5.** Traveler selects a flight.
- **B6.** System displays return flights.
- **B7.** Traveler selects a return flight.
- **B8.** System displays details of the flight.
- **B9.** Traveler confirms the flight.
- **B10.** User provides a userid and password to proceed with buying a ticket.
- **B11.** Traveler provides passenger information.
- **B12.** System displays available seats.
- **B13.** Traveler selects seats.
- **B14.** Traveler provides credit card information and billing address.
- **B15.** System provides a confirmation number.

### 2.2 Alternative Flows

- **A1. Comparison of flights from nearby airports**
  - *A1.1.* In step B3 the Traveler selects the option “Compare surrounding airports.”
  - *A1.2.* The system shows a list of airports within 100 miles of the departure and destination airports.
  - *A1.3.* The Traveler selects which airports shall be considered.
  - *A1.4.* The flow returns to step B4 of the basic flow.
- **A2. Sorting the flights**
  - *A2.1.* After step B4 the Traveler changes the sorting of the flights.
  - *A2.2.* The system presents the flights sorted by a selected criterion.
  - *A2.3.* The flow returns to step B5 of the basic flow.
- **A3. Saving the itinerary**
  - *A3.1.* After step B8 the Traveler selects an option to save the itinerary and exit.
  - *A3.2.* The system returns to the home page.
  - *A3.3.* The use case ends.
- **A4. Going back to return flight selection**
  - *A4.1.* After step B8 the Traveler returns to return flight selection.
  - *A4.2.* The flow returns to step B6 of the basic flow.
- **A5. Going back to outbound flight selection**
  - *A5.1.* After step B8 the Traveler returns to outbound flight selection.
  - *A5.2.* The flow returns to step B4 of the basic flow.
- **A6. New user**
  - *A6.1.* After step B9 the Traveler selects the option New User.
  - *A6.2.* The system prompts for user information.
  - *A6.3.* The Traveler registers by providing first and last name, address, e-mail address, and selected password.
  - *A6.4.* The system confirms that the e-mail address is unique and will be treated as the user ID.
  - *A6.5.* The flow returns to step B11 of the basic flow.
- **A7. New user ID is not available**
  - *A7.1.* After step A6.3 of alternative flow A6, the system returns a message that the supplied e-mail ID is already taken.
  - *A7.2.* The Traveler provides a new e-mail address.
  - *A7.3.* The flow returns to step A6.4.
- **A8. Wrong password**
  - *A8.1.* After step B10 of the basic flow, the system returns an error message saying that the password is wrong.
  - *A8.2.* The Traveler supplies the correct combination of e-mail and password.
  - *A8.3.* The flow returns to step B11 of the basic flow.

---

## 3. Special Requirements

- FEAT-1, FEAT-6, FEAT-19, FEAT-25, FEAT-40, FEAT-41, FEAT-44, FEAT-45 stated in the project vision document.

---

## 4. PreConditions

- Traveller must be logged into the website.

---

## 5. PostConditions

- The website communice to the existing flight booking system.
- The traverler will be received a confirm email.

---

## 6. Extension Points

1. **Name:** Comparison of flights from nearby airports  
   **Location:** In step B3 of the basic flow
2. **Name:** Sorting the flights  
   **Location:** After step B4 of the basic flow
3. **Name:** Saving the itinerary  
   **Location:** After step B8 of the basic flow
4. **Name:** Going back to return flight selection  
   **Location:** After step B8 of the basic flow
5. **Name:** Going back to outbound flight selection  
   **Location:** After step B8 of the basic flow
6. **Name:** New user  
   **Location:** After step B9 of the basic flow
7. **Name:** New user ID is not available  
   **Location:** After step A6.3 of the alternative flow A6
8. **Name:** Wrong password  
   **Location:** After step B10 of the basic flow

---

## 7. Context diagram

```mermaid
flowchart LR
    User([User]) --> UC((Book a flight))
    UC --> ARS([Airline Reservation System])
flowchart TD
    Start(( )) --> EnterURL([Enter URL])
    EnterURL --> Home([System shows home page])
    Home --> Search([Enter flight data search flights])
    Search --> D1{Include nearby airports?}
    
    D1 -- Yes --> AirportPage([System displays airport page])
    AirportPage --> SelectAirports([Select airports])
    SelectAirports --> Outbound([System displays outbound flights])
    D1 -- No --> Outbound
    
    Outbound --> D2{Do you want to change sort criteria?}
    D2 -- yes --> ChangeSort([Change search criteria])
    ChangeSort --> Outbound
    D2 -- No --> SelectFlight([Select a flight])
    
    SelectFlight --> ReturnFlights([System displays return flights])
    ReturnFlights --> SelectReturn([Select return flight])
    SelectReturn --> Details([System displays detail of the flight])
    
    Details --> D3{Do you want to save itinerary and exit?}
    D3 -- Yes --> SaveItin([Save itinerary])
    SaveItin --> End(( ))
    
    D3 -- No --> D4{Do you want to change return flight?}
    D4 -- Yes --> SelectReturn
    D4 -- No --> D5{Change outbound flight?}
    D5 -- Yes --> SelectFlight
    D5 -- No --> Confirm([Confirm the flight])
    
    Confirm --> D6{Are you a new user?}
    D6 -- Yes --> Register([Register])
    Register --> D7{Is ID available?}
    D7 -- No --> Register
    D7 -- Yes --> ProvideInfo([Provide passenger information])
    
    D6 -- No --> Login([Login])
    Login --> D8{Is password correct?}
    D8 -- No --> Login
    D8 -- Yes --> ProvideInfo
    
    ProvideInfo --> Seats([System displays available seats])
    Seats --> SelectSeats([Select seats])
    SelectSeats --> Billing([Enter billing information])
    Billing --> ConfirmNum([System provides confirm number and sent to traveller's email])
    ConfirmNum --> End
