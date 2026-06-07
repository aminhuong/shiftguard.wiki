# Data Model

## Data Store

```js
{
  employees: [],
  shifts: [],
  breaks: [],
  leaves: [],
  alerts: []
}
```

## Employee

```js
{
  employeeId: 1,
  name: 'Alex Nguyen',
  role: 'DEALER',
  department: 'Table Games',
  status: 'ACTIVE'
}
```

## Shift

```js
{
  shiftId: 1,
  employeeId: 1,
  managerId: 10,
  date: '2026-06-07',
  startTime: '19:00',
  endTime: '03:00',
  actualEndTime: '03:30',
  status: 'CLOSED'
}
```

## Break

```js
{
  breakId: 1,
  shiftId: 1,
  employeeId: 1,
  startTime: '20:00',
  endTime: '20:15',
  breakMinutes: 15
}
```

## Leave

```js
{
  leaveId: 1,
  employeeId: 1,
  type: 'SICK',
  startDate: '2026-06-01',
  endDate: '2026-06-02',
  days: 2,
  year: 2026
}
```

## Alert

```js
{
  alertId: 1,
  employeeId: 1,
  managerId: 10,
  type: 'BREAK_OVERDUE',
  message: 'Employee has worked more than the allowed time without a break.',
  status: 'OPEN',
  createdAt: '2026-06-07T21:15:00'
}
```

## Alert Types

* `BREAK_OVERDUE`
* `INSUFFICIENT_BREAK`
* `OVERTIME_ON_FLOOR`
* `HIGH_SICK_LEAVE`
* `HIGH_ANNUAL_LEAVE`
* `SHIFT_NOT_CLOSED`
