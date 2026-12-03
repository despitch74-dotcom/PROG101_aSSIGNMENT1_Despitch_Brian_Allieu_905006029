# PROG101_aSSIGNMENT1_Despitch_Brian_Allieu_905006029
Patient registration system for programming

Hospital Patient Registration System (Sierra Leone)

*Course:* (PROG 101) Principles of Programming Logic and Design  
*Institution:* Limkokwing University of Creative Technology – Sierra Leone (Faculty of Information Communication Technology)  
*Student:* Despitch Brian Allieu  
*Student ID:* 905006029  
*Class:* BSEM 1101F (Semester 1)  
*Lecturer / Examiner:* Mr. Laggah  

---

## Overview

This repository contains the problem analysis, computational thinking breakdown, structured algorithm, modular pseudocode, and Flowgorithm flowchart for a *Hospital Patient Registration System* designed for public healthcare facilities in Freetown, Sierra Leone (such as Connaught Hospital, Rokupa Government Hospital, and Lumley Government Hospital).

Currently, patient registration relies on manual paper ledgers, leading to long queues, misplaced medical histories, unreadable entries, and limited health data for hospital administration. This project designs a logical, offline-capable, open-source registration workflow built around *Digital Public Goods (DPG)* standards and aligned with *UN Sustainable Development Goals (SDG 3 & SDG 9)*.

---

## Key Features

* *Interactive Main Menu Loop:* Continuous navigation supporting new patient registration, returning patient lookup, daily reporting, and clean system exit.
* *Automated Unique Patient ID Generation:* Generates sequential, facility-coded identifiers (e.g., CON-2026-001, CON-2026-002).
* *Strict Input Validation & Error Recovery:* Uses WHILE validation loops to reject empty strings, out-of-range ages (0–120), invalid genders (Male / Female), and invalid marital statuses (Single, Married, Divorced, Widowed).
* *Automated Priority Triage Flagging:* Automatically flags vulnerable patients—children under 5 (age < 5) and elderly patients (age >= 60)—for Priority triage.
* *Fast Returning Patient Retrieval:* Searches stored records by Patient ID, full name, or contact number.
* *Daily Summary Reporting:* Aggregates total registrations, gender breakdown, and daily priority triage counts for hospital management and Ministry of Health reporting.

---

## Functional Modules

| Module | Function / Procedure | Parameters | Returns | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| *Main Menu* | mainMenuLoop() | None | Void | Displays options 1–4, validates user selection, and dispatches modules. |
| *Patient Registration* | generatePatientID(counter) | counter (Integer) | String | Formats and returns a zero-padded unique ID (CON-2026-XXX). |
| *Patient Registration* | getValidAge() | None | Integer | Prompts and loops until age is between 0 and 120. |
| *Patient Registration* | getValidGender() | None | String | Prompts and loops until gender is 'Male' or 'Female'. |
| *Patient Registration* | registerPatient() | None | Void | Captures validated fields, assigns triage level, saves record, and confirms ID. |
| *Patient Search* | searchPatient() | None | Void | Searches patientRecords by Patient ID, full name, or phone number. |
| *Reporting* | displayDailyReport() | None | Void | Outputs total patients, male/female counts, and priority triage totals. |

---

## Structured Pseudocode

```text
BEGIN HospitalPatientRegistrationSystem
  // Constants and Global Variables
  CONSTANT HOSPITAL_CODE <- "CON"
  CONSTANT CURRENT_YEAR  <- 2026
  CONSTANT MIN_AGE       <- 0
  CONSTANT MAX_AGE       <- 120

  DECLARE patientRecords AS LIST <- EMPTY
  DECLARE patientCounter AS INTEGER <- 0
  DECLARE maleCount      AS INTEGER <- 0
  DECLARE femaleCount    AS INTEGER <- 0
  DECLARE priorityCount  AS INTEGER <- 0
  DECLARE menuChoice     AS INTEGER <- 0

  // Function 1: Generate Unique Patient ID
  FUNCTION generatePatientID(counter AS INTEGER) RETURNS STRING
    DECLARE paddedNum AS STRING
    IF counter < 10 THEN
      paddedNum <- "00" + TO_STRING(counter)
    ELSE IF counter < 100 THEN
      paddedNum <- "0" + TO_STRING(counter)
    ELSE
      paddedNum <- TO_STRING(counter)
    END IF
    RETURN HOSPITAL_CODE + "-" + TO_STRING(CURRENT_YEAR) + "-" + paddedNum
  END FUNCTION

  // Function 2: Validate Age Input
  FUNCTION getValidAge() RETURNS INTEGER
    DECLARE ageInput AS INTEGER
    DISPLAY "Enter Patient Age (0 - 120): "
    INPUT ageInput
    WHILE ageInput < MIN_AGE OR ageInput > MAX_AGE DO
      DISPLAY "Invalid age. Please enter a value between 0 and 120: "
      INPUT ageInput
    END WHILE
    RETURN ageInput
  END FUNCTION

  // Function 3: Validate Gender Input
  FUNCTION getValidGender() RETURNS STRING
    DECLARE genderInput AS STRING
    DISPLAY "Enter Gender (Male / Female): "
    INPUT genderInput
    WHILE genderInput <> "Male" AND genderInput <> "Female" DO
      DISPLAY "Invalid gender. Please enter 'Male' or 'Female': "
      INPUT genderInput
    END WHILE
    RETURN genderInput
  END FUNCTION

  // Procedure 4: Register New Patient
  PROCEDURE registerPatient()
    DECLARE fullName, address, contact, status, condition, patientID, priority AS STRING
    DECLARE age AS INTEGER
    DECLARE gender AS STRING

    DISPLAY "Enter Patient Full Name: "
    INPUT fullName
    WHILE fullName = "" DO
      DISPLAY "Name cannot be empty. Enter Patient Full Name: "
      INPUT fullName
    END WHILE

    age <- getValidAge()
    gender <- getValidGender()

    DISPLAY "Enter Residential Address: "
    INPUT address
    WHILE address = "" DO
      DISPLAY "Address cannot be empty. Enter Address: "
      INPUT address
    END WHILE

    DISPLAY "Enter Contact Phone Number: "
    INPUT contact
    WHILE contact = "" DO
      DISPLAY "Contact cannot be empty. Enter Phone Number: "
      INPUT contact
    END WHILE

    DISPLAY "Enter Marital Status (Single / Married / Divorced / Widowed): "
    INPUT status
    WHILE status <> "Single" AND status <> "Married"
          AND status <> "Divorced" AND status <> "Widowed" DO
      DISPLAY "Invalid status. Enter Single, Married, Divorced, or Widowed: "
      INPUT status
    END WHILE

    DISPLAY "Enter Presenting Medical Condition / Complaint: "
    INPUT condition
    WHILE condition = "" DO
      DISPLAY "Condition cannot be empty. Enter Medical Condition: "
      INPUT condition
    END WHILE

    patientCounter <- patientCounter + 1
    patientID <- generatePatientID(patientCounter)

    IF age < 5 OR age >= 60 THEN
      priority <- "Priority"
      priorityCount <- priorityCount + 1
    ELSE
      priority <- "Standard"
    END IF

    IF gender = "Male" THEN
      maleCount <- maleCount + 1
    ELSE
      femaleCount <- femaleCount + 1
    END IF

    APPEND {patientID, fullName, age, gender, address, contact, status, condition, priority} TO patientRecords
    DISPLAY "Registration Successful! Thank you, " + fullName + "."
    DISPLAY "Assigned Patient ID: " + patientID + " | Triage Level: " + priority
  END PROCEDURE

  // Procedure 5: Search Returning Patient
  PROCEDURE searchPatient()
    DECLARE searchKey AS STRING
    DECLARE found AS BOOLEAN <- FALSE
    DISPLAY "Enter Patient ID, Full Name, or Contact Number to search: "
    INPUT searchKey
    FOR EACH record IN patientRecords DO
      IF record.patientID = searchKey OR record.fullName = searchKey
         OR record.contact = searchKey THEN
        DISPLAY "Record Found -> ID: " + record.patientID + ", Name: " + record.fullName
                + ", Age: " + TO_STRING(record.age) + ", Condition: " + record.condition
        found <- TRUE
      END IF
    END FOR
    IF found = FALSE THEN
      DISPLAY "No matching patient record found for: " + searchKey
    END IF
  END PROCEDURE

  // Procedure 6: Display Daily Summary Report
  PROCEDURE displayDailyReport()
    DISPLAY "=== DAILY HOSPITAL REGISTRATION SUMMARY ==="
    DISPLAY "Total Patients Registered : " + TO_STRING(patientCounter)
    DISPLAY "Male Patients             : " + TO_STRING(maleCount)
    DISPLAY "Female Patients           : " + TO_STRING(femaleCount)
    DISPLAY "Priority Triage Cases     : " + TO_STRING(priorityCount)
  END PROCEDURE

  // Main Menu Loop
  WHILE menuChoice <> 4 DO
    DISPLAY "1. Register New Patient"
    DISPLAY "2. Search Returning Patient"
    DISPLAY "3. View Daily Summary Report"
    DISPLAY "4. Exit System"
    DISPLAY "Select an option (1 - 4): "
    INPUT menuChoice

    IF menuChoice = 1 THEN
      CALL registerPatient()
    ELSE IF menuChoice = 2 THEN
      CALL searchPatient()
    ELSE IF menuChoice = 3 THEN
      CALL displayDailyReport()
    ELSE IF menuChoice = 4 THEN
      DISPLAY "System closed. Have a productive shift."
    ELSE
      DISPLAY "Invalid menu option. Please select 1, 2, 3, or 4."
    END IF
  END WHILE
END HospitalPatientRegistrationSystem
