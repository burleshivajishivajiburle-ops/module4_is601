# Project Install Instructions

## install

1. clone
2. pip install -r requirements.txt

## Setup

1. Create and Activate Python Virtual Environmrnt.
   python -m venv venv
   source venv/bin/acticate

## Run

1. Execute the main.py file which triggers the calaculator App.
   python main.py

## Testing

1. pytest
2. pytest --cov

## My Understandings
1. The operations in the app contains basic calculatons with functions such as addition, subtraction, multiplication, and division.
2. Used Read-Eval-Print Loop for continuous user interaction.
3. The calculator in this app conatins how we used these operations.
4. Input Validation and Error Handling has been performed.
5. Followed the DRY Principle and other professional practices.
6. The system uses a CalculationFactory to create and execute calculations and maintains a history of all operations performed during the session.
7. The Github workflows does automated testing using github actions.
8. Modular Design: The application is separated into distinct, reusable modules for operations, calculation management, and the user interface, strictly adhering to the DRY principle.
9. Comprehensive Testing: Achieved 100% test coverage using exhaustive unit and parameterized tests for all operations and the CalculationFactory.
10. Continuous Integration (CI): GitHub Actions is configured to automatically run tests and strictly enforce the 100% test coverage requirement on every push to the repository.
