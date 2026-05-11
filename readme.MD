# TASK 4 - Hospital Management System | Advance Backend Task

This project is the probable final task for the FastAPI Advanced Backend module. It implements a secure medical management system with role-based access control, automated conflict handling for appointments, and validated file management.

## Project Structure
The code is organized using a service-layer pattern to keep the logic separate from the API routes. 
- /app/routers: Contains all the API endpoints.
- /app/services: Handles the business logic (like checking for double-bookings).
- /app/models: Defines the SQLite database structure.
- /app/schemas: Pydantic models for data validation and serialization.
- /app/utils: Helper functions for authentication and file validation.

## Key Features
- **Authentication**: Uses JWT tokens with Bcrypt password hashing.
- **RBAC**: Three distinct roles (Admin, Doctor, Patient) with specific permissions.
- **Appointments**: Logic to prevent double-booking the same doctor at the same time.
- **File Handling**: Upload system for patient reports that validates file extension and size (Max 5MB).
- **Pagination**: Implemented on Doctor and Patient list views to handle large datasets.
- **Background Tasks**: Simulated email notifications triggered when appointment statuses change.

## Installation and Setup
1. Create a virtual environment: `python -m venv .venv`
2. Activate the environment: `.venv\Scripts\activate`
3. Install dependencies: `pip install -r requirements.txt`
4. Run the server: `python -m uvicorn Backend.app.main:app --reload`

## Testing
To run the automated test suite, use the following command from the root directory:
python -m pytest
