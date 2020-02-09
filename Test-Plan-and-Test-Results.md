The table below shows information about the Test Plan and what the result of each test is (Failed, Passed, or Blocked).

## Table of Contents
* SQL Tests
  * MySQL Tests
  * SQLite Tests
  * General Small Tests
* NoSQL Tests
  * Couchbase Tests
  * MongoDB Tests
* FileHandler Tests
 
## SQL Tests

### MySQL

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |

### SQLite

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |

### General Tests

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |
| 36 | A | The SQLDatabase table list | SQL Database Test | The SQLDatabase should be able to determine what tables it has | Passed | Passed |
| 37 | A | The SQLDatabase view list | SQL Database Test | The SQLDatabase should be able to determine what views it has | Passed | Passed |
| 38 | A | The SQLDatabase view update | SQL Database Test | The SQLDatabase should be able to determine what needs to change between two sets of views | Passed | Passed |
| 39 | A | The SQLDatabase different tables | SQL Database Test | The SQLDatabase should be able to determine what needs to change between two sets of tables | Passed | Passed |
| 40 | A | The SQLDatabase table comparison | SQL Database Test | The SQLDatabase should be able to determine what needs to change between two tables | Passed | Passed |
| 41 | A | The SQLDatabase update table list | SQL Database Test | The SQLDatabase should be able to determine which tables need to be updated using two lists of tables | Passed | Passed |
| 42 | A | The SQLDatabase first steps list | SQL Database Test | The SQLDatabase should be able to determine which SQL Statements needed to be run first | Passed | Passed |

## NoSQL Tests

### Couchbase Tests

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |

### MongoDB Tests

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |
| 43 | A | The Collection constructor and getters | Collection Test | The Collection object should have a name, set of indices, size and capped flag passed in which are then the same as what is returned by the getters | Passed | Passed |
| 44 | A | The Collection equality | Collection Test | The Collection object should be able to determine when two collections are the same | Passed | Passed |
| 45 | A | The MongoDB collection list | MongoDB Test | The MongoDB object should be able to determine what collections exist | Passed | Passed |
| 46 | A | The MongoDB collection addition | MongoDB Test | The MongoDB object should be able to determine when a collection needs to be added | Passed | Passed |
| 47 | A | The MongoDB collection removal | MongoDB Test | The MongoDB object should be able to determine when a collection needs to be removed | Passed | Passed |
| 48 | A | The MongoDB collection modification | MongoDB Test | The MongoDB object should be able to determine when a collection needs to be modified | Passed | Passed |

## FileHandler Tests

| ID | Priority | Requirements | Type | Test Instructions | Expected Result | Actual Result |
| -- | -------- | ------------ | ---- | ----------------- | --------------- | ------------- |
