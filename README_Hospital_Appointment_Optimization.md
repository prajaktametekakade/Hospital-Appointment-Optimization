# Hospital Appointment Optimization & Patient Flow Analysis

## Project Overview

This portfolio case study analyzes hospital appointment attendance
patterns and explores opportunities to improve appointment scheduling
and patient flow. The analysis uses a cleaned appointment dataset and a
two-page Power BI dashboard.

## Business Problem

Missed appointments may reduce appointment-slot utilization, create
scheduling inefficiencies, and delay access for other patients. The
project provides baseline metrics and segment-level visibility to
support further investigation.

## Objectives

-   Establish baseline appointment and no-show metrics.
-   Analyze attendance by lead time, age group, gender, SMS status, and
    neighbourhood.
-   Build an interactive Power BI dashboard.
-   Document business and functional requirements.
-   Define UAT checks and propose operational improvements.

## Tools Used

-   Python / Jupyter Notebook -- data cleaning and preparation.
-   Power BI -- data model, KPI calculations, visualizations and
    slicers.
-   draw.io -- AS-IS and proposed TO-BE process-flow diagrams.
-   Microsoft Word -- BRD, FRD, UAT and supporting documentation.

## Dataset

The cleaned dataset contains 110,527 appointment records and 16 columns.
`AppointmentID` identifies an appointment; `PatientId` may repeat
because a patient can have multiple appointments.

## Key Findings

  Measure                                  Result
  ------------------------------------- ---------
  Total appointments                      110,527
  Attended appointments                    88,208
  Missed appointments                      22,319
  Overall no-show rate                     20.19%
  Same-day no-show rate                     4.65%
  15--30 day lead-time no-show rate        32.59%
  Above 30-day lead-time no-show rate      33.00%
  Age 18--35 no-show rate                  23.82%
  SMS-received group no-show rate          27.57%
  No-SMS group no-show rate                16.70%

These are observed associations, not evidence of causation. In
particular, the higher observed rate in the SMS-received group does not
show that SMS causes missed appointments.

## Dashboard Pages

1.  **Appointment Overview** -- overall KPIs and breakdowns by lead
    time, age, gender and SMS status.
2.  **Neighbourhood Analysis** -- top neighbourhoods by missed
    appointment count and no-show rate, with Gender and SMS status
    slicers.

## Documentation

-   Business Requirements Document (BRD)
-   Functional Requirements Document (FRD)
-   Data Dictionary
-   UAT Test Plan and results
-   Project Summary & Business Insights
-   AS-IS and proposed TO-BE process-flow diagrams
-   Business Recommendations & Action Plan
-   Interview Preparation Guide

## Limitations

-   This is an analytical portfolio prototype, not a production hospital
    system.
-   It is not integrated with a live EHR or scheduling platform.
-   The AS-IS workflow is illustrative and has not been validated
    against a specific hospital.
-   The TO-BE workflow is proposed and has not been implemented.
-   No causal claims or realized operational improvements are made.
-   Formal business-owner sign-off remains pending.

## Proposed Future Work

-   Validate business definitions and workflows with stakeholders.
-   Review privacy, consent and communication requirements.
-   Agree pilot population, intervention, baseline and success targets.
-   Evaluate appointment confirmation and slot reallocation using
    additional operational data.
