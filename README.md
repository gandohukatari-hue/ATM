# ATM
This program formulates deposits, withdrawls, balance checking and exit at users will.
def simple_atm():
    balance = 1000
    attempts = 3
    pin = "1234"
    while True:
        verify = input("Enter your PIN: ")
        if verify == pin:
            print("Access Granted")
            while True:
                print(f"\n1.Deposit\n2.Withdraw\n3.Balance\n4.Exit")
                choice = input("Enter your choice: ").lower()
                if choice == "exit" or choice == "4":
                    print("Cancelled")
                    return
                elif choice == "1":
                    amount = int(input("Enter amount for deposit: "))
                    balance += amount
                    print(f"Deposited. New balance: {balance}")
                elif choice == "2":
                    amount = int(input("Enter amount for withdrawal: "))
                    balance -= amount
                    print(f"Withdrawn! New balance: {balance}")
                elif choice == "3":
                    print(f"Balance: {balance}")
                else:
                    print("Invalid option!")
        else:
            attempts -= 1
            if attempts == 0:
                break
