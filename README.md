# Project2
Airgead Banking Application
#include "Investment.h"

int main() {
    
    // Create investment object
    Investment investment;
    
    // Collect user input
    investment.getUserInput();
    
    // Display entered values
    investment.displayInputData();
    
    // Display report without monthly desposits
    investment.displayReportWithoutDeposits();
    
    // Display report with monthly deposits
    investment.displayReportWithDeposits();
    
    return 0;
}
#ifndef AIRGEAD_INVESTMENT_H_
#define AIRGEAD_INVESTMENT_H_

class Investment {
    
public:
    
    //Constructor
    Investment();
    
    void getUserInput();
    
    void displayInputData() const;
    
    void displayReportWithoutDeposits() const;
    
    void displayReportWithDeposits() const;
    
private:
    // Investment data members
    double m_initialInvestment;
    double m_monthlyDeposit;
    double m_annualInterest;
    int m_numberOfYears;
    
    // Calculates one month of interest
    double calculateMonthlyInterest(double balance) const;
};

#endif // !AIRGEAD_INVESTMENT_H_


#include "Investment.h"

#include <iostream>
#include <iomanip>
#include <limits>

using namespace std;

// Default constructor
Investment::Investment() {
    m_initialInvestment = 0.0;
    m_monthlyDeposit = 0.0;
    m_annualInterest = 0.0;
    m_numberOfYears = 0;
}


// Collect investment information from the user
void Investment::getUserInput() {
    
    cout << "******************************" << endl;
    cout << "************ Data Input ************" << endl;
    
    cout << "Initial Investment Amount: ";
    cin >> m_initialInvestment;
    
    cout << "Monthly Deposit: ";
    cin >> m_monthlyDeposit;
    
    cout << "Annual Interest (%): ";
    cin >> m_annualInterest;
    
    cout << "Number Of Years: ";
    cin >> m_numberOfYears;
    
}

// Show all user-entered values
void Investment::displayInputData() const {
    
    cout << fixed << setprecision(2);
    
    cout << "\n******************************" << endl;
    cout << "************ Data Input ************" << endl;
    
    cout << "\nDEBUG VALUES" << endl;
    cout << "Initial Investment Amount: $" << m_initialInvestment << endl;
    cout << "Monthly Deposit: $" << m_monthlyDeposit << endl;
    cout << "Annual Interest: %" << m_annualInterest << endl;
    cout << "Number Of Years: " << m_numberOfYears << endl;
    
    // Hold Program until user presses enter
    cout << "\nPress enter to continue...";
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
    cin.get();
}

// Calculate monthly interest
double Investment::calculateMonthlyInterest(double balance) const {
    
    return balance * ((m_annualInterest / 100.0) / 12.0);
}

// Generate report without addional monthly deposits
void Investment::displayReportWithoutDeposits() const {
    
    // Start with the initial investment amount
    double balance = m_initialInvestment;
    
    cout << endl;
    cout << " Balance and Interest Without Additional Monthly Deposits" << endl;
    cout << "==========================================================" << endl;
    cout << left << setw(10) << "Year" << setw(25) << "Year End Balance" << "Year End Earned Interest" << endl;
    cout << "----------------------------------------------------------" << endl;
    
    // Loop through each year
    for (int year = 1; year <= m_numberOfYears; ++year) {
        double interestEarned = 0.0;
        
        // Process 12 months of deposits and interest
        for (int month = 1; month <= 12; ++month) {
            
            // Calculate interest on updated balance
            double monthlyInterest = calculateMonthlyInterest(balance);
            interestEarned += monthlyInterest;
            
            balance += monthlyInterest;
        }
        
        // Display yearly results
        cout << fixed << setprecision(2) << left << setw(10) << year << setw(25) << balance << interestEarned << endl;
    }
    
}

void Investment::displayReportWithDeposits() const {
    
    
    double balance = m_initialInvestment;
    
    cout << endl;
    cout << "  Balance and Interest With Additional Monthly Deposits" << endl;
    cout << "==========================================================" << endl;
    cout << left << setw(10) << "Year" << setw(25) <<"Year End Balance" << "Year End Earned Interest" << endl;
    cout << "----------------------------------------------------------" << endl;
    
    //Loop through each year
    for (int year = 1; year <= m_numberOfYears; ++year) {
        double interestEarned = 0.0;
        
        //Process 12 months of deposits and interest
        for (int month = 1; month <= 12; ++month) {
            balance += m_monthlyDeposit;
            
            // Calculate interest on updated balance
            double monthlyInterest = calculateMonthlyInterest(balance);
            interestEarned += monthlyInterest;
            
            balance += monthlyInterest;
        }
        
        // Display yearly results
        cout << fixed << setprecision(2) << left << setw(10) << year << setw(25) << balance << interestEarned << endl;
    }
}
        
        
    
