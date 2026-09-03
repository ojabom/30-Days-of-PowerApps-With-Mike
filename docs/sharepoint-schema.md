# SharePoint Schema

Create these lists in an approved learning site. Use the names exactly as written during the challenge.

## General rules

- Create important column names without spaces first so SharePoint internal names remain readable.
- You may later change the display label shown in SharePoint while retaining the internal name.
- Keep the built-in `ID`, `Created`, `Created By`, `Modified` and `Modified By` fields.
- Index columns used frequently in filters before the list becomes large.
- Do not use real personal or confidential data in the public challenge.

## RequestCategories

| Column | Type | Required | Notes |
| --- | --- | ---: | --- |
| `Title` | Single line of text | Yes | Category name |
| `CategoryCode` | Single line of text | Yes | Short unique code used in examples |
| `Description` | Multiple lines of text | No | Plain text |
| `DefaultApprover` | Person or Group | No | Single person only |
| `DefaultTargetDays` | Number | Yes | Whole number, default 5 |
| `IsActive` | Yes/No | Yes | Default Yes |
| `SortOrder` | Number | Yes | Whole number |

Recommended indexes: `IsActive`, `CategoryCode`.

## ServiceDeskUsers

| Column | Type | Required | Notes |
| --- | --- | ---: | --- |
| `Title` | Single line of text | Yes | User display name |
| `UserEmail` | Single line of text | Yes | Store lowercase; enforce unique values where appropriate |
| `AppRole` | Choice | Yes | Requester, Approver, Administrator |
| `IsActive` | Yes/No | Yes | Default Yes |
| `Notes` | Multiple lines of text | No | Non-sensitive administration note |

Recommended indexes: `UserEmail`, `IsActive`, `AppRole`.

This list configures the application experience. It does not replace SharePoint list, item or site permissions.

## ServiceRequests

| Column | Type | Required | Notes |
| --- | --- | ---: | --- |
| `Title` | Single line of text | Yes | Short request title |
| `RequestReference` | Single line of text | No | Assigned after creation, for example `SR-000123` |
| `Description` | Multiple lines of text | Yes | Plain text |
| `Category` | Lookup | Yes | Lookup to `RequestCategories:Title` |
| `Priority` | Choice | Yes | Low, Normal, High, Urgent |
| `RequestStatus` | Choice | Yes | Draft, Submitted, Awaiting Information, Approved, Rejected, In Progress, Completed, Cancelled |
| `RequestedBy` | Person or Group | Yes | Single person |
| `AssignedTo` | Person or Group | No | Single person |
| `RequiredBy` | Date and Time | No | Date only |
| `SubmittedOn` | Date and Time | No | Date and time |
| `DecisionComment` | Multiple lines of text | No | Plain text |
| `DecidedBy` | Person or Group | No | Single person |
| `DecidedOn` | Date and Time | No | Date and time |
| `CompletedOn` | Date and Time | No | Date and time |
| `IsArchived` | Yes/No | Yes | Default No |
| Attachments | Built-in | No | Keep enabled for the challenge |

Recommended indexes: `RequestedBy`, `RequestStatus`, `Category`, `SubmittedOn`, `IsArchived`.

## RequestActivities

| Column | Type | Required | Notes |
| --- | --- | ---: | --- |
| `Title` | Single line of text | Yes | Short activity summary |
| `Request` | Lookup | Yes | Lookup to `ServiceRequests:ID` |
| `ActivityType` | Choice | Yes | Created, Updated, Commented, Submitted, Approved, Rejected, Assigned, Completed, Cancelled |
| `ActivityMessage` | Multiple lines of text | No | Plain text user-safe description |
| `FromStatus` | Single line of text | No | Previous status snapshot |
| `ToStatus` | Single line of text | No | New status snapshot |
| `PerformedBy` | Person or Group | Yes | Single person |
| `PerformedOn` | Date and Time | Yes | Date and time |

Recommended indexes: `Request`, `ActivityType`, `PerformedOn`.

## Why some values are snapshots

`FromStatus` and `ToStatus` are stored as text in the activity history because they describe what was true at that event. They should not change if the current request status changes later.

## Reference generation

SharePoint assigns `ID` after creating the record. A later app or flow update can set:

```powerfx
"SR-" & Text(ID, "000000")
```

Do not use a client-calculated item count as a unique identifier. Simultaneous submissions can receive the same count.
