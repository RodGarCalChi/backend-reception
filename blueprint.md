# Blueprint

## Overview

This document outlines the plan for configuring the database connection for the .NET web application.

## Current Task

### Create and Configure Database

1.  **Provide SQL Commands**: Explain how to create a new database, a SQL Server login (username and password), and a user within the database mapped to that login.
2.  **Update Connection String**: Modify `appsettings.Development.json` to use the new credentials instead of a trusted connection.
3.  **Explain DbContext Configuration**: Provide an explanation and code snippet on how to register the `DbContext` in `Program.cs` to use the connection string.
