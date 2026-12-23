# Incredible Travel Agency

## Website Travel Agency
### Vision
**Version <1.0>**

---

| **Website Travel Agency** | **Version:** `<1.0>` |
| :--- | :--- |
| Vision | **Date:** 21/08/2017 |
| Document identifier: PTT | |

---

## Revision History

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| `<21/08/2017>` | `<1.0>` | `<details>` | `<name>` |
| | | | |
| | | | |
| | | | |

---

## Table of Contents

1. [Introduction](#1-introduction)
   - [1.1 Purpose](#11-purpose)
   - [1.2 Scope](#12-scope)
   - [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
   - [1.4 References](#14-references)
   - [1.5 Overview](#15-overview)
2. [Positioning](#2-positioning)
   - [2.1 Business Opportunity](#21-business-opportunity)
   - [2.2 Problem Statement](#22-problem-statement)
   - [2.3 Product Position Statement](#23-product-position-statement)
3. [Stakeholder and User Descriptions](#3-stakeholder-and-user-descriptions)
   - [3.1 Market Demographics](#31-market-demographics)
   - [3.2 Stakeholder Summary](#32-stakeholder-summary)
   - [3.3 User Summary](#33-user-summary)
   - [3.4 User environment](#34-user-environment)
   - [3.5 Key Stakeholder/User Needs](#35-key-stakeholderuser-needs)
   - [3.6 Alternatives and Competition](#36-alternatives-and-competition)
4. [Product Overview](#4-product-overview)
   - [4.1 Product Perspective](#41-product-perspective)
   - [4.2 Summary of Capabilities](#42-summary-of-capabilities)
   - [4.3 Assumptions and Dependencies](#43-assumptions-and-dependencies)
   - [4.4 Cost and Pricing](#44-cost-and-pricing)
   - [4.5 Licensing and Installation](#45-licensing-and-installation)
5. [Product Features](#5-product-features)
6. [Constraints](#6-constraints)
7. [Quality Ranges](#7-quality-ranges)
8. [Precedence and Priority](#8-precedence-and-priority)
9. [Other Product Requirements](#9-other-product-requirements)
   - [9.1 System Requirements](#91-system-requirements)
   - [9.2 Performance Requirements](#92-performance-requirements)
   - [9.3 Environmental Requirements](#93-environmental-requirements)
10. [Documentation Requirements](#10-documentation-requirements)
    - [10.1 User Manual](#101-user-manual)
    - [10.2 Online Help](#102-online-help)
    - [10.3 Installation Guides, Configuration, Read Me File](#103-installation-guides-configuration-read-me-file)
    - [10.4 Labeling and Packaging](#104-labeling-and-packaging)
11. [Appendix 1 - Feature Attributes](#11-appendix-1---feature-attributes)
```[cite: 1]

---

**Mẹo nhỏ khi sử dụng:**
- Mình đã đồng bộ lại số thứ tự các mục con của phần **3** (`3.5`, `3.6`) và phần **9** (`9.1`, `9.2`, `9.3`) cho khớp 100% với nội dung thực tế trong tài liệu (trong bản gốc `.doc`, mục lục bị lệch số so với nội dung bên dưới).
- Nếu bạn dùng các trình đọc Markdown khác (như Obsidian hoặc Notion), cú pháp `#ten-tieu-de` này vẫn hoạt động tốt trên GitHub, GitLab, VS Code, Typora và hầu hết các nền tảng web. Nếu bạn muốn xuất lại **toàn bộ tài liệu** kèm sẵn mục lục liên kết này để copy một lần thì báo mình nhé!

---

# Vision

## 1. Introduction

The purpose of this document is to collect, analyze and define high-level needs and features of the *Website Travel Agency*. It focuses on the capabilities needed by the stakeholders, and the target users, and <u>why</u> these needs exist. The details of how the *Website Travel Agency* fulfils these needs are detailed in the use-case and supplementary specifications.

### 1.1 Purpose
The user’s or customer’s view of the product be developed, specified at the level of key stakeholder needs and features of the system.

### 1.2 Scope
This document will focus on developing and specifying the high level stakeholder’s features of the system. It relates to the airline reservation systems, car rental systems and hotel reservation systems that coordinated with the travel company. All features in this document took from the Stakeholder’s Requests document of this project.

### 1.3 Definitions, Acronyms and Abbreviations
Please reference to the project Glossary for all of the definitions of all terms, acronyms, and abbreviations used in this document.

### 1.4 References
[1] Stakeholder’s Requests document.

### 1.5 Overview
This document is organized as standard template of vision document in the Requisite-Pro tool of IBM.

---

## 2. Positioning

### 2.1 Business Opportunity
When a website is operated successfully, the company will have the opportunity to expand its range of customers around the world, including travelers and service providers worldwide, to potentially increase profits many times when compared to the old operating approach of the company.

### 2.2 Problem Statement
This section provides a statement summarizing the problem being solved by this project.

| | |
| :--- | :--- |
| The problem of | *Building the website for the travel agency* |
| Stakeholders | *Owner of the Travel Agency, User1 (USA), User2 (other country), Customer service representative, Content manager, Administrator, Developer, Hotel provider, Airline representative, Car rental agent.* |
| The impact of which is | *Can replace the old operating procedures of the company.* |
| A successful solution would | *Potentially increase profits of company by reaching to a wide range of customers.* |

### 2.3 Product Position Statement
This is an order product, not a commercial production, the owner is a travel agency.

---

## 3. Stakeholder and User Descriptions

This section provides a profile of the stakeholders and users involved in the project and the key problems that they perceive to be addressed by the proposed solution. It does not describe their specific requests or their requirements, instead it provides the background and justification for why the requirements are needed.

### 3.1 Market Demographics
This is an order product, not a commercial production, the owner is a travel agency. However, it can compete with other travel websites.

### 3.2 Stakeholder Summary
This section will present a summary list of all the identified stakeholders of project.

| Name | Represents | Role |
| :--- | :--- | :--- |
| Stakeholder 1: Travel agency owner. | Stakeholder Requests (interview document) | - Approve the result & fund the *project*.<br>- Run the agency, maximize profit from sales by maximize the number of airplane tickets sold, number of hotel rooms booked, and number of cars rented. |
| Stakeholder 2: End users:<br>- User1 (USA) | Stakeholder Requests (workshops and story boarding) | - Use the website directly.<br>- Visit or reserve travel services |
| Stakeholder 3: End users:<br>- User2 (other countries) | Stakeholder Requests (document – emails) | - Use the website directly.<br>- Visit or reserve travel services |
| Stakeholder 4: Customer service representative | Stakeholder Requests (Role playing) | - Use the website directly.<br>- Make direct support interactions with customers |
| Stakeholder 5: Content manager, Administrator, Developer | Stakeholder Requests (workshops) | - Develop and administrate the website.<br>- Review web content |
| Stakeholder 6: Hotel provider, Airline representative, Car rental agent | Stakeholder Requests (workshops) | - Visit & provide their services on the website. |

### 3.3 User Summary

| Name | Description | Stakeholder |
| :--- | :--- | :--- |
| Mr. X | Mr. X’s information (name, address, email, phone, fax, …) | Stakeholder1 |
| Mr. Y1, Y2, Y3 | Mr. Y’s information (name, address, email, phone, fax, …) | Stakeholder2 |
| ….. | …. | …. |
| | | Stakeholder6 |

### 3.4 User environment
The application will be platform-independent, and it will be available through the user's browsers.

### 3.5 Key Stakeholder/User Needs
- The goal of running the travel agency is *maximize profit from sales and from referrals by maximize Number of airplane tickets sold, number of hotel rooms booked, and number of cars rented.*
- The key problem with existing solutions: *limited the number of customers, because they must call to make reservations.*
- The solution for the current problem: *Online sales (by website) – that can reach to a wide range of customers.*

The stakeholder’s needs/requests of the travel website can be seen in the Stakeholder’s Request of this project.

### 3.6 Alternatives and Competition
The website be a competitor to other similar website as:
- http://travel.yahoo.com
- www.expedia.com
- www.cheaptickets.com
- www.travelocity.com

---

## 4. Product Overview

This section provides a high level view of the product capabilities, interfaces to other applications and systems configurations. This section consists of three subsections as: (1) product perspective; (2) product functions; (3) assumptions and dependencies.

### 4.1 Product Perspective
The website is a totally self-contained product and platform-independent. It will be available through the browser of end-users. However, it needs to interface with the Airline Reservation System, Car Rental System and the Hotel Reservation System.

The following figure shows a context model of website.
*Figure 1: The context model of the online travel agency.*

### 4.2 Summary of Capabilities
In this section give you the summarization the major benefits and features the product will provide. A following table listing the key benefits and their supporting features are support by website.

**Customer Support System**

| Customer Benefit | Supporting Features |
| :--- | :--- |
| Owner of Travel Agency’s controlling and tracing to the run of Agency can be improved | Admin and login website with all of roles |
| Facilitate Travelers in visiting, searching and booking favorite services at the best prices with the high security and easily. | Search, see and book, modify of service reservations, register, login, logout and modify accounts with the necessary helps. |
| Improving the quality and speed of the customer service representative’s tarks. | Login, logout, search, update, report the customer’s reservations of services and online char for help. |
| Content manager, Administrator, Developer can control the web content and maintain the website easily and quickly. | Download, upload, fixed issues, help, login, logout, read histories. |
| Increase the benefit of Hotel provider, Airline representative, Car rental agent when their services can be appear on the top website and can be reached to all customers on the world. | Find, see and upload information of services and advertising. |

### 4.3 Assumptions and Dependencies

### 4.4 Cost and Pricing:

### 4.5 Licensing and Installation
*Operating License* & hosting (domain name) of website.

---

## 5. Product Features

- Website will allow travelers book flights
- Website will allow travelers to buy airline tickets
- Website will allow travelers booked hotel rooms
- Website that will allow travelers reserve car hire
- At the page, where service providers can submit their requests will be protected by a password and ID
- Customers will have ID and Password when buying tickets
- Website will be installed on the company providing web hosting
- The website will provide information about the attractiveness of the tours
- With the return flight and abroad, users can compare prices of flights, or compare flights from nearby airports
- Website will determine airports based on airport code or the name of the nearest city name.
- If the customer has previously purchased tickets, no need to repeat the same information such as address and credit
- Payment by Pay-pal is possible
- The dates will be displayed in the format that set up in the browser of the user computer
- A list of available flights includes following information: flight number, time of take off, time to each stop of flight
- List of flights can be sorted by price
- Website provides the ability to compare car hire prices between companies that provide cars
- The cost of renting a car will display all the information of applicable taxes
- Website will display a down pushed calendar to help people input dates
- The search utility allows administrator & customer service representative to find the reservations (car rental, air tickers)
- All transactions and error occurred are saved in a log book and available for administrators
- When submitting content, the administrator can send text files without using html tags
- On the input screen, website will indicate the forced data fields by the marked *
- Users can cancel the pre-order tickets at any time before the final of certification tickets occurs
- The customer service representative can cancel the transaction of hotel reservations, car rental reservations
- Customers can choose to sort the list of flights by price or by number of minimum stopping point.
- Customers can choose seats when booked plane tickets or the purchase of airline tickets
- Customers will have the opportunity to know they need to purchase tickets in one way or two ways
- Website allows editing of information (seat) of a transaction booked a plane ticket.
- When registering services, customers will need to provide information about addresses, dates of stay, number of adults,
- The service providers will provide information as address, phone number, fax, email, deductions, the payment method
- Customers do not need a deposit when renting services booked in the hotel room, rental car, airplane tickets
- Customers can agree with the service provider of delaying flights, hotel rooms

---

## 6. Constraints

- Website will be developed within 3 months from when customers sign the Vision document

---

## 7. Quality Ranges

- The users after training can use all functions of Website and the number of maked mistakes no more than 2 errors per a day
- The training time for users is 2 weeks
- The tab is available separately for the functional capacity of Website
- On each page of screen, there is a default next button that suggests a default flow

---

## 8. Precedence and Priority

---

## 9. Other Product Requirements

- The users of website are administrator, customer service representative and content manager

### 9.1 System Requirements
- Use the process of software developing object- oriented with RUP approach.
- Rational Rose and Requisite-Pro are available.

### 9.2 Performance Requirements
- The reliability of the website can be compared to other commercial Websites
- The website's performance can be compared to other commercial Websites

### 9.3 Environmental Requirements
- Website is independent of the platform
- Website will be tested with the latest version of the most commonly browsers as FireFox, Chrome
- Website may interact with flight reservation system (available)

---

## 10. Documentation Requirements

### 10.1 User Manual
- Website provides online manual helps
- The Customer service representative, the content manager and administrators will have the help documentation

### 10.2 Online Help
- Help online is available for all end-users.

### 10.3 Installation Guides, Configuration, Read Me File
- File installation guides, configuration file and read me file are available for all user.

### 10.4 Labeling and Packaging
- None

---

## 11. Appendix 1 - Feature Attributes

- Features will be given attributes that can be used to evaluate, track, prioritize and manage the product items proposed for implementation. For detail of the attributes for each feature can see in the database of this project.
- The attributes for each feature include: *status, benefit, effort, risk, stability, target release, assigned to, reason*.

---
*Confidential | Online Travel Agency, 2017*
```[cite: 1]
