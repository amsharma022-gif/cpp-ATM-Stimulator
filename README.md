#include <iostream>
using namespace std;

int main(){
    float balance = 10000;
    int choice;
    float amount;

    while (true) {
        cout << "Welcome to the ATM!" << endl;
        cout << "for Balance Enquiry press 1" << endl;
        cout << "for Cash Deposit press 2" << endl;
        cout << "for Cash Withdraw press 3" << endl;
        cout << "for Exit press 4" << endl;
        cout << "Please enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                cout << "Your current balance is: " << balance << endl;
                break;
            case 2:
                cout << "Enter the amount to deposit: ";
                cin >> amount;
                if (amount <= 0) {
                    cout << "Invalid amount! Please enter value greater than 0." << endl;
                    cout << "Your current balance is: " << balance << endl;
                }
                else {
                    balance += amount;
                    cout << "Amount deposited successfully!" << endl;
                    cout << "Your current balance is: " << balance << endl;
                }
                break;
            case 3:
                cout << "Enter the amount to withdraw: ";
                cin >> amount;
                if (amount <= 0) {
                    cout << "Invalid amount! Please enter value greater than 0." << endl;
                    cout << "Your current balance is: " << balance << endl;
                }
                else if (amount < balance) {
                    balance -= amount;
                    cout << "Amount withdrawn successfully!" << endl;
                    cout << "Your current balance is: " << balance << endl;
                }
                else {
                    cout << "Insufficient balance!" << endl;
                    cout << "your current balance is: " << balance << endl;
                }
                break;
            case 4:
                cout << "Thankyou for using ATM. Goodbye!" << endl;
                return 0;
            default:
                cout << "Invalid choice, please try again!" << endl;
        }
    }

    return 0;
}
