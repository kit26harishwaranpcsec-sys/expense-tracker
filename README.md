```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

struct Expense {
    string name;
    float amount;
};

int main() {
    Expense e[100];
    int choice, count = 0;
    float total = 0, budget;

    cout << "===== EXPENSE TRACKER =====\n";
    cout << "Enter Monthly Budget: ";
    cin >> budget;

    do {
        cout << "\n1. Add Expense";
        cout << "\n2. View Expenses";
        cout << "\n3. Total Expenses";
        cout << "\n4. Remaining Balance";
        cout << "\n5. Exit";
        cout << "\nEnter Choice: ";
        cin >> choice;

        if (choice == 1) {
            if (count >= 100) {
                cout << "Expense limit reached!\n";
                continue;
            }

            cout << "Enter Expense Name: ";
            cin >> e[count].name;

            cout << "Enter Amount: ";
            cin >> e[count].amount;

            total += e[count].amount;
            count++;

            ofstream file("expenses.txt", ios::app);
            file << e[count-1].name << " "
                 << e[count-1].amount << endl;
            file.close();

            cout << "Expense Added Successfully!\n";
        }

        else if (choice == 2) {
            cout << "\nExpense Details:\n";

            for (int i = 0; i < count; i++) {
                cout << e[i].name << " - Rs."
                     << e[i].amount << endl;
            }
        }

        else if (choice == 3) {
            cout << "Total Expenses: Rs." << total << endl;
        }

        else if (choice == 4) {
            cout << "Remaining Balance: Rs."
                 << budget - total << endl;
        }

        else if (choice == 5) {
            cout << "Thank You!\n";
        }

        else {
            cout << "Invalid Choice!\n";
        }

    } while (choice != 5);

    return 0;
}
```
