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
