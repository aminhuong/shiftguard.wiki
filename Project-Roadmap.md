# Project Roadmap

## MVP 1 - Project Setup & Data Store

Goal: Set up the project foundation.

Tasks:

* Set up Node.js project
* Set up Jest
* Create `src` folder
* Create `dataStore.js`
* Implement `clear`
* Add tests for `clear`

## MVP 2 - Employee & Shift Management

Goal: Create the basic employee and shift system.

Tasks:

* Implement `validEmployeeName`
* Implement `validEmployeeRole`
* Implement `employeeCreate`
* Implement `employeeDetails`
* Implement `employeeExists`
* Implement `shiftCreate`
* Implement `shiftDetails`
* Implement `calculateShiftDuration`
* Implement `isOvertime`

## MVP 3 - Break & Leave Compliance

Goal: Add break and leave compliance logic.

Tasks:

* Implement `getRequiredBreakMinutes`
* Implement `getMaxWorkMinutesBeforeBreak`
* Implement `breakAdd`
* Implement `calculateBreakDuration`
* Implement `isBreakOverdue`
* Implement `hasEnoughBreak`
* Implement `checkBreakCompliance`
* Implement `leaveAdd`
* Implement `leaveSummary`
* Implement `isHighLeaveUsage`

## MVP 4 - Alerts & Reports

Goal: Add manager alerts and reporting.

Tasks:

* Implement `alertCreate`
* Implement `managerAlertList`
* Implement `closeAlert`
* Implement `dailyComplianceReport`
* Implement `employeeComplianceSummary`
