#include <iostream>
using namespace std;

int main() {

    int marks;
    int attendance;

    cout << "Enter your marks: ";
    cin >> marks;

    cout << "Enter your attendance percentage: ";
    cin >> attendance;

    if (marks >= 85) {
        if (attendance >= 80) {
            cout << "Full Scholarship";
        } else {
            cout << "No Scholarship";
        }
    }
    else if (marks >= 70) {
        cout << "Partial Scholarship";
    }
    else {
        cout << "No Scholarship";
    }

    return 0;
}
