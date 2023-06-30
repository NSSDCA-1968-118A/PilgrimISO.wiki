## Requirements and Analysis

The application needs to have the capability to add, delete, update, and retrieve important information about a business. To accomplish this, the data should be stored in a database following the relational model. I have chosen PostgreSQL as preferred database due to its open-source nature and permissive software license, which aligns with the program's licensing requirements. PostgreSQL will handle the persistence of information required by the application.

## Design

When interacting with the database, it is crucial to handle user input carefully to prevent SQL injections. Although JDBC provides mechanisms for sanitizing inputs, they can be cumbersome to use.

## Implementation

#

## Testing

Login and Registration tests have been done.
