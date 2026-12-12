Secure Dual-Authentication Electronic Voting Machine (EVM) using ESP32, STM32, RFID (RC522), Fingerprint Sensor (R307), and TFT LCD Display

ABSTRACT

Electronic voting systems must address voter eligibility, duplicate participation, reliable vote recording, and clear operation. This project presents a laboratory-scale dual-authentication electronic voting machine prototype that separates voter authentication from ballot processing using two microcontrollers: an ESP32 authentication unit and an STM32F103C8 voting unit.
The ESP32 interfaces with an MFRC522 RFID reader, an R307 fingerprint sensor, and an ILI9341 TFT display. The RFID card identifier is checked against locally stored voter records. For a registered voter, the fingerprint sensor performs biometric verification, and the returned template identifier is compared with the expected template associated with the voter record. Following successful verification of both factors, the ESP32 sends an authorization message through a UART connection to the STM32 voting unit.
The STM32 controls the candidate-selection interface, accepts a valid candidate selection, and maintains candidate-wise vote totals. The prototype also includes status indicators, a cancellation input, result display, and a guarded reset sequence. The design emphasizes separation of authentication and voting functions, readable user feedback, and structured testing of the hardware interfaces.
The system is intended for educational demonstration. It does not provide election-grade security, cryptographic end-to-end verifiability, an independent audit trail, or certified resistance to biometric spoofing. Its plain-text UART authorization message and persistent-storage behaviour require further security and reliability improvements before any real-world use.
Keywords: Electronic voting machine, dual authentication, RFID, fingerprint verification, ESP32, STM32F103C8, UART, embedded systems.

INTRODUCTION

1.1 Background

Electronic voting machines are designed to record voter selections and produce vote totals through an electronic process. In addition to accepting a candidate selection, a voting system must control access to the ballot, prevent repeated participation, preserve recorded results, and provide understandable feedback to the user.
A single identification method may not be sufficient for a demonstration system intended to explore voter verification. An RFID card can provide a convenient, contactless identifier, but the card may be lost, borrowed, or copied. Fingerprint verification provides a second type of evidence by comparing a presented fingerprint against an enrolled template. Combining these two methods can make casual impersonation more difficult than relying on either factor alone. However, the combination does not by itself prove legal identity or guarantee resistance to spoofing.
This project investigates a dual-authentication workflow using an ESP32 and an STM32F103C8 microcontroller. The ESP32 performs RFID and fingerprint checks, while the STM32 manages candidate selection and vote counting. The division of responsibilities is intended to make the system easier to develop, test, and maintain.
The project is a laboratory prototype for studying embedded authentication, sensor interfacing, serial communication, display control, and voting-state management. It is not intended to replace certified election equipment.

1.2 Aim and Objectives

Aim

To design and implement an educational electronic voting prototype that uses RFID and fingerprint verification to control access to a separate voting unit.

Objectives

1.	Interface an MFRC522 RFID reader with the ESP32 for card identification.
2.	Store and retrieve authorized voter records using non-volatile storage.
3.	Interface an R307 fingerprint sensor with the ESP32 and verify the returned fingerprint template identifier.
4.	Provide user prompts and authentication status through an ILI9341 TFT display.
5.	Establish UART communication between the ESP32 authentication unit and STM32 voting unit.
6.	Enable the STM32 voting interface only after receiving an accepted authorization message.
7.	Implement candidate selection and candidate-wise vote counting.
8.	Test the sensor interfaces, serial communication, and voting workflow.
9.	Identify security and reliability limitations that require further development.

1.3 Scope of the Project

The project covers the design and integration of a small-scale, locally operated voting prototype. It includes RFID identification, fingerprint matching, inter-controller UART communication, candidate selection, vote tallying, and display feedback.
The system uses a locally enrolled voter set and a demonstration ballot. The scope includes hardware testing and software debugging under laboratory conditions. It does not include deployment in public elections, legal voter registration, certified biometric verification, or independent election auditing.
The prototype’s UART authorization message is plain text. It does not include cryptographic message authentication or replay protection. The system therefore demonstrates a functional embedded workflow, not a complete secure-election solution. These limitations are also noted in the project’s source report. 

1.4 Significance of the Project

The project provides practical experience in integrating several embedded subsystems into a coordinated application. The authentication unit combines RFID, fingerprint sensing, display control, and non-volatile data access. The voting unit handles authorization reception, candidate input, vote totals, and result display.
Separating the two functions also creates a useful engineering exercise in defining an interface between independently programmed microcontrollers. The UART link must use compatible signal connections, baud rate, message format, and state transitions. This makes the project relevant to embedded firmware development, hardware integration, and system-level debugging.

LITERATURE REVIEW 

Electronic voting systems have become an important area of research due to the 
increasing need for secure, reliable, and efficient election processes. Existing studies 
have focused on improving voter authentication, vote recording, result accuracy, and 
election transparency. Different hardware and software approaches have been 
investigated to minimize unauthorized access and improve the reliability of electronic 
voting operations [1], [2]. 
 
Security is one of the major considerations in electronic voting systems. Research has 
explored cryptographic techniques, distributed consensus mechanisms, and secure 
authorization methods to protect election records and ensure that voting results are 
generated from valid transactions. These approaches highlight the importance of 
controlling access to voting operations and maintaining the integrity of recorded results 
[1]. Hardware-based voting architectures have also been developed using 
programmable logic and embedded processing platforms to perform candidate 
selection, vote validation, and result calculation [2]. 
 
In addition to security, election integrity and independent verification are important 
factors in electronic voting. Various auditing techniques, including pre-election testing, 
post-election auditing, parallel testing, and manual verification, have been studied to 
identify possible errors and security vulnerabilities. Voter-verifiable paper audit trails 
have also been introduced to provide an additional method of checking electronically 
recorded votes [3], [4]. These approaches demonstrate that accurate vote counting 
should be supported by proper verification and auditing procedures. 
 
User confidence and acceptance also influence the successful adoption of electronic 
voting technologies. Studies have examined the relationship between perceived 
security, overall trust, system performance, and public acceptance. These findings 
indicate that electronic voting systems should provide reliable operation, 
understandable user interaction, and confidence in the voting process [5]. 
 
Based on the existing research, the proposed project focuses on developing a dual
authentication electronic voting prototype using RFID and fingerprint verification. The 
system uses an ESP32 microcontroller for voter authentication and an STM32 
microcontroller for candidate selection and vote counting. By combining two 
authentication methods and separating authentication from voting operations, the 
project explores a practical embedded-system approach to controlling access to the 
voting process.

2.1 Research Gap 

Existing electronic voting systems face practical challenges related to implementation 
complexity, hardware requirements, voter authentication, and result verification. 
Cryptography-based systems offer advanced security but require complex protocols and 
infrastructure [1]. FPGA-based systems need specialized hardware and HDL 
development [2], while optical-scan and VVPAT-based systems involve additional 
paper-based auditing and verification mechanisms [3], [4]. Some studies also focus 
more on public trust and acceptance than on practical embedded hardware 
implementation [5]. 
 
To address these practical considerations, the proposed system uses RFID and 
fingerprint-based dual authentication with ESP32 and STM32 microcontrollers. The 
ESP32 verifies voter identity using an RFID card and an R307 fingerprint sensor, while 
the STM32 handles candidate selection and vote counting through UART 
communication. An ILI9341 TFT display provides system status and user feedback. 
 
Therefore, the project presents a cost-conscious and modular embedded-system 
prototype that combines two-stage voter authentication with a separate voting unit. 
However, it does not include cryptographic UART authentication, replay protection, 
VVPAT, or independent election auditing, and is intended for academic demonstration 
rather than real-world election deployment. 

2.2 Problem Statement 

A basic electronic voting prototype may accept a vote after a single credential check or 
may provide limited control over repeated participation. A card-only approach depends 
on possession of the card, while a fingerprint-only approach may lack a separate first
stage voter identifier. A prototype also requires a defined communication process 
between voter verification and ballot control. 
 
The project addresses these design issues by implementing a two-stage authentication 
process. The ESP32 first validates the RFID identifier against locally stored voter 
records. It then checks the fingerprint template associated with that record. Only after 
both checks succeed does it transmit an authorization message to the STM32 voting 
unit. 
 
The system also requires predictable behavior when a card is unregistered, a fingerprint 
does not match, a sensor is unavailable, a user cancels the session, or communication 
fails. These cases must be considered as part of the design rather than treating 
successful authentication as the only possible operating condition. 

SYSTEM DESCRIPTION AND METHODOLOGY 

3.1 System Architecture 
 
The proposed system is divided into two physically separate modules. 
Module 1 — Authentication Unit 
 ESP32 microcontroller with MFRC522 RFID reader and registered cards. 
 R307 fingerprint sensor for biometric verification. 
 ILI9341 TFT display, status LEDs, buzzer, and cancel button. 
 ESP32 Preferences storage for registered voter records. 
 
Module 2 — Voting Unit 
 
 STM32F103C8 microcontroller with candidate-selection buttons. 
 Display for voting status, candidate information, and results. 
 Candidate-wise vote counting and result management. 
 
The ESP32 sends AUTH through UART only after successful RFID and fingerprint 
verification. The STM32 receives it through USART1 RX (PA10) and enables the 
voting process.

<img width="408" height="304" alt="image" src="https://github.com/user-attachments/assets/f77d6f95-80d2-4a29-8d51-00525e15df9f" />

3.2 System Workflow 
 
The overall process is shown below. 

<img width="291" height="419" alt="image" src="https://github.com/user-attachments/assets/6908a81a-6d24-4d95-b2e6-983ad4714f30" />

3.3 Module 1: Authentication Unit 
 
3.3.1 RFID Identification 
The authentication process begins when a voter presents an RFID card to the MFRC522 
reader. The ESP32 reads the card identifier and searches the saved voter records. 
If the identifier is not found, the system rejects the card and does not proceed to 
fingerprint verification. If the identifier is registered, the system displays the associated 
voter ID and requests a fingerprint. 
 
3.3.2 Voter-Record Storage 
The ESP32 stores voter identifiers in its Preferences non-volatile storage. The 
authentication firmware reads the saved records to determine whether a scanned card is 
registered. 
For the current prototype, the stored record contains an RFID UID and a voter ID. The 
fingerprint template mapping is handled by the authentication firmware. The storage 
design is intended for a small demonstration database, not a secure or scalable voter
registration system. 
The authentication program should access the saved records in read-only mode during 
normal voting. Registration and database maintenance should be performed through a 
separate, controlled process. 
 
3.3.3 Fingerprint Verification 
After a registered RFID card is identified, the ESP32 requests a fingerprint scan from 
the R307 sensor. The sensor searches its enrolled templates and returns a matching 
template identifier when a match is detected. 
The ESP32 compares this returned identifier with the expected fingerprint template 
assigned to the voter record. Authorization is allowed only if the identifiers match. 
 
If the sensor does not detect a fingerprint, returns an unexpected template, or cannot 
communicate, the authentication sequence should stop without sending the 
authorization message.

<img width="302" height="479" alt="image" src="https://github.com/user-attachments/assets/f7a985ba-c38c-4187-b47f-c78a8bc35dda" />

3.3.4 User Feedback 
The ILI9341 TFT display provides prompts and status information during the 
authentication process. The intended sequence is: 
1. Display the welcome message. 
2. Prompt the voter to scan an RFID card. 
3. Display the registered voter ID after a successful card check. 
4. Request fingerprint verification. 
5. Display the result of fingerprint matching. 
6. Send authorization only after both checks succeed. 
 
The LEDs and buzzer provide additional status feedback. The exact indication should 
be consistent for success, rejection, cancellation, and sensor error conditions.






