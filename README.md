# Bank-Management-System
#include <bits/stdc++.h>
using namespace std;
struct Account {
    long id;
    string name;
    double balance;
    string pin;

    void deposit(double amt) { balance += amt; }
    bool withdraw(double amt) {
        if (balance >= amt) {
            balance -= amt;
            return true;
        }
        return false;
    }

    string serialize() const {
        // CSV format: id,name,balance,pin
        return to_string(id) + "," + name + "," + to_string(balance) + "," + pin;
    }

    static Account deserialize(const string &line) {
        Account a;
        stringstream ss(line);
        string token;
        getline(ss, token, ','); a.id = stol(token);
        getline(ss, a.name, ',');
        getline(ss, token, ','); a.balance = stod(token);
        getline(ss, a.pin, ',');
        return a;
    }
};


class Bank {
    unordered_map<long, Account> accounts;

public:
    void loadFromFile(const string &filename) {
        ifstream fin(filename);
        string line;
        while (getline(fin, line)) {
            if (!line.empty()) {
                Account a = Account::deserialize(line);
                accounts[a.id] = a;
            }
        }
    }

    void saveToFile(const string &filename) {
        ofstream fout(filename, ios::trunc);
        for (auto &p : accounts) {
            fout << p.second.serialize() << "\n";
        }
    }

    void createAccount(long id, const string &name, double balance, const string &pin) {
        if (accounts.count(id)) {
            cout << " Account already exists!\n";
            return;
        }
        accounts[id] = {id, name, balance, pin};
        cout << " Account created for " << name << " with balance: " << balance << endl;
    }

    void deposit(long id, double amt) {
        if (!accounts.count(id)) { cout << " Account not found!\n"; return; }
        accounts[id].deposit(amt);
        cout << " Deposit successful. New balance: " << accounts[id].balance << endl;
    }

    void withdraw(long id, double amt) {
        if (!accounts.count(id)) { cout << " Account not found!\n"; return; }
        if (accounts[id].withdraw(amt))
            cout << " Withdraw successful. New balance: " << accounts[id].balance << endl;
        else
            cout << " Insufficient funds.\n";
    }

    void showBalance(long id) {
        if (!accounts.count(id)) { cout << " Account not found!\n"; return; }
        cout << "Balance for " << accounts[id].name << ": " << accounts[id].balance << endl;
    }
};


int main() {
    Bank bank;
    string filename = "accounts.csv";

    // Load existing data
    bank.loadFromFile(filename);

    int choice;
    while (true) {
        cout << "\nBank Management System ;
        cout << "1. Create Account\n";
        cout << "2. Deposit\n";
        cout << "3. Withdraw\n";
        cout << "4. Show Balance\n";
        cout << "5. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        if (choice == 1) {
            long id; string name, pin; double balance;
            cout << "Enter account ID: "; cin >> id;
            cout << "Enter name: "; cin >> name;
            cout << "Enter initial balance: "; cin >> balance;
            cout << "Set a 4-digit PIN: "; cin >> pin;
            bank.createAccount(id, name, balance, pin);
        }
        else if (choice == 2) {
            long id; double amt;
            cout << "Enter account ID: "; cin >> id;
            cout << "Enter amount to deposit: "; cin >> amt;
            bank.deposit(id, amt);
        }
        else if (choice == 3) {
            long id; double amt;
            cout << "Enter account ID: "; cin >> id;
            cout << "Enter amount to withdraw: "; cin >> amt;
            bank.withdraw(id, amt);
        }
        else if (choice == 4) {
            long id;
            cout << "Enter account ID: "; cin >> id;
            bank.showBalance(id);
        }
        else if (choice == 5) {
            cout << "Saving data & exiting...\n";
            bank.saveToFile(filename);
            break;
        }
        else {
            cout << " Invalid choice. Try again.\n";
        }
    }
    return 0;
}
