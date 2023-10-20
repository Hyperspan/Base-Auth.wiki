# BaseErrorCodes Class

The `BaseErrorCodes` class is a part of the `Base.Shared` namespace in your application. This class serves as a central repository for error codes and their corresponding error messages. Error codes are essential for identifying and handling errors in software systems, making debugging and troubleshooting more efficient.

## Overview

The `BaseErrorCodes` class contains a collection of error code constants and their associated error messages. These error codes are organized into different regions, making it easier to categorize and manage them based on their use cases.

### Error Code Structure

- Error codes are in the format `XXYYYZZZ`, where:
  - `XX` represents the category or module (e.g., `00` for System, `01` for Authentication, `02` for Database).
  - `YYY` is a unique identifier for the specific error within that category.
  - `ZZZ` offers additional details if needed.

### Error Messages

The class also provides descriptive error messages corresponding to each error code. These messages offer clarity and help developers understand the nature of the error.

## Error Code Categories

The `BaseErrorCodes` class organizes error codes into different categories or regions to facilitate better error management. Here are the primary categories:

### 00 System

- `UnknownSystemException` (Error Code: 00SYS001)
  - Description: Some Unknown Error occurred.
- `NotImplemented` (Error Code: 00SYS002)
  - Description: Method not implemented.
- `ArgumentNull` (Error Code: 00SYS003)
  - Description: The argument passed was null.
- `NullValue` (Error Code: 00SYS004)
  - Description: The value is null.

### 01 Authentication

- `EmailTaken` (Error Code: 01AU001)
  - Description: This email address is already taken.
- `PasswordNotStrong` (Error Code: 01AU002)
  - Description: Password is not strong enough. Please try another password.
- `IncorrectCredentials` (Error Code: 01AU003)
  - Description: Credentials provided are not correct.
- `UserNotFound` (Error Code: 01AU004)
  - Description: The User was not found.
- `EmailNotVerified` (Error Code: 01AU005)
  - Description: The email address is not verified.
- `MobileNotVerified` (Error Code: 01AU006)
  - Description: Mobile No. is not verified.
- `RoleExists` (Error Code: 01AU007)
  - Description: The Role already exists in the database.
- `IdentityError` (Error Code: 01AU008)
  - Description: Something went wrong while processing the request.

### 02 Database

- `NullConnectionString` (Error Code: 02DB001)
  - Description: The connection string passed was null.

## Usage

Developers can use the `BaseErrorCodes` class to handle errors within the application. When an error occurs, they can reference the appropriate error code and its associated message to provide meaningful feedback to users or log error details for debugging purposes.

## Conclusion

The `BaseErrorCodes` class is a valuable component for maintaining error codes and messages in your application. Proper error code management enhances error handling and contributes to a more robust and maintainable software system.

Feel free to expand this documentation with additional error codes or any other relevant information as your application evolves.
