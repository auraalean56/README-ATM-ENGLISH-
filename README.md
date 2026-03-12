# ATM SIMULATE PROGRAM

## 
This project is a simple ATM simulation written in Python. The program is an interactive console application that allows the user to manage a bank balance.
The system is designed to simulate basic ATM operations, including checking the balance, depositing money, and withdrawing money. The variable saldo is the account balance, and it is initialized with a value of 5,000,000 pesos.

How it works

1. The program starts by defining the variable saldo, which stores the user’s current account balance.

2. The system displays a menu with four options: check balance, deposit money, withdraw money, and exit the program.

3. The program asks the user to choose an option using the input function.

4. f the user selects option 1, the system prints the current balance stored in the variable saldo.

5. If the user selects option 2, the program requests a deposit amount and checks if the value is greater than zero. If the condition is valid, the system adds the amount to the balance and shows the updated total.

6. If the user selects option 3, the program asks for a withdrawal amount. The system verifies that the value is positive and that the account has enough funds before completing the transaction.

7. If the user selects option 4, the program prints a goodbye message and the session ends.


> The program is currently running in a continuous loop and is waiting for user input to perform ATM operations.


