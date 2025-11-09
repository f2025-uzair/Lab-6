# Lab-6
TASK 1 :Write a program that prompts the user to input three numbers and then displays them in ascending order (from smallest to largest). 
#code here#include <iostream>
using namespace std;

int main() {
    int num1, num2, num3;

    // Ask the user for input
    cout << "Enter three numbers: ";
    cin >> num1 >> num2 >> num3;

    int smallest, middle, largest;

    // Compare and sort manually
    if (num1 <= num2 && num1 <= num3) {
        smallest = num1;
        if (num2 <= num3) {
            middle = num2;
            largest = num3;
        } else {
            middle = num3;
            largest = num2;
        }
    } else if (num2 <= num1 && num2 <= num3) {
        smallest = num2;
        if (num1 <= num3) {
            middle = num1;
            largest = num3;
        } else {
            middle = num3;
            largest = num1;
        }
    } else {
        smallest = num3;
        if (num1 <= num2) {
            middle = num1;
            largest = num2;
        } else {
            middle = num2;
            largest = num1;
        }
    }

    // Display numbers in ascending order
    cout << "Numbers in ascending order: " 
         << smallest << ", " << middle << ", " << largest << endl;

    return 0;
}

TASK 2 : : What is the output of the following program: 
#include <iostream>
using namespace std;

int main() {
    int b = 6, c = 5;
    if (b++ >= 7 && ++c == 5)
        b += c;
    else
        cout << b-- << endl;
    return 0;
}
OUTPUT= 7

TASK 3: What is the output of the following program: 
<img width="345" height="400" alt="image" src="https://github.com/user-attachments/assets/ac7e67d0-e8b0-4347-a711-a6177beb53a1" />
Write output here:
5010050100

TASK 4:: What is the output of the following program: CLO1, CLO
#include <iostream>
using namespace std;
int main() {
    int n = 0;
    if ('A' == 'a')
        n = 1;
    else if ('A' > 'a')
        n = 2;
    else
        n = 3;
    cout << n << endl;
    return 0;
    }
    OUTPUT=3
    TASK 5:Q5: Evaluate the following: CLO1, CLO2
Sr	Expression	Result
A	6 <= 6) && (5 < 3)	False
B	(6 <= 6) || (5 < 3)	True
C	(5 != 6)	True
D	(5 < 3) && (6 <= 6) || (5 !=6)	True
E	(5 < 3) && ((6 <= 6) || (5 !=6))	False
F	!((5 < 3) && ((6 <= 6) || (5 !=6)))	True
G	!(12 > 25) && !(18 < 17)	True

TASK 6:
IF AND ELSE CASE:
#if else if code here
#include <iostream>
#include <string>
using namespace std;

int main() {
    string gas;
    double speed;

    cout << "Enter the name of the gas (Carbon dioxide, Air, Helium, Hydrogen): ";
    getline(cin, gas);

    if (gas == "Carbon dioxide" || gas == "carbon dioxide") {
        speed = 258.0;
    }
    else if (gas == "Air" || gas == "air") {
        speed = 331.5;
    }
    else if (gas == "Helium" || gas == "helium") {
        speed = 972.0;
    }
    else if (gas == "Hydrogen" || gas == "hydrogen") {
        speed = 1270.0;
    }
    else {
        cout << "Unknown gas entered!" << endl;
        return 0; // exit program if gas not found
    }

    cout << "Speed of sound in " << gas << " = " << speed << " m/s" << endl;

    return 0;
}
SWITCH CASE:
#switch case code here
#include <iostream>
using namespace std;

int main() {
    int gasChoice;
    double speed;

    cout << "Select the gas by entering a number:\n";
    cout << "1. Carbon dioxide\n2. Air\n3. Helium\n4. Hydrogen\n";
    cout << "Enter your choice (1-4): ";
    cin >> gasChoice;

    switch (gasChoice) {
        case 1:  // Carbon dioxide
            speed = 258.0;
            cout << "Speed of sound in Carbon dioxide = " << speed << " m/s" << endl;
            break;
        case 2:  // Air
            speed = 331.5;
            cout << "Speed of sound in Air = " << speed << " m/s" << endl;
            break;
        case 3:  // Helium
            speed = 972.0;
            cout << "Speed of sound in Helium = " << speed << " m/s" << endl;
            break;
        case 4:  // Hydrogen
            speed = 1270.0;
            cout << "Speed of sound in Hydrogen = " << speed << " m/s" << endl;
            break;
        default:
            cout << "Invalid choice!" << endl;
    }

    return 0;
}
TASK 7:
IF AND ELSE CASE:
#solution code in if else if:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int choice;
    double distance, time;
    const double air = 1100, water = 4900, steel = 16400;
    cout << "Speed of Sound Calculator\n";
    cout << "1. Air\n";
    cout << "2. Water\n";
    cout << "3. Steel\n";
    cout << "Enter your choice (1-3): ";
    cin >> choice;
    if (choice >= 1 && choice <= 3) {
        cout << "Enter distance (feet): ";
        cin >> distance;

        if (distance < 0) {
            cout << "Error: Distance cannot be negative.";
            return 0;
        }
        if (choice == 1)
            time = distance / air;
        else if (choice == 2)
            time = distance / water;
        else
            time = distance / steel;
        cout << fixed << setprecision(4);
        cout << "Time taken: " << time << " seconds\n";
    }
    else {
        cout << "Invalid input! Please choose 1, 2, or 3.";
    }
    return 0;
}

SWITCH CASE: 
#code here
#include <iostream>
using namespace std;

int main() {
    int choice;
    double distance, time;
    const double air = 1100, water = 4900, steel = 16400;

    cout << "Speed of Sound Calculator\n";
    cout << "1. Air\n";
    cout << "2. Water\n";
    cout << "3. Steel\n";
    cout << "Enter your choice (1-3): ";
    cin >> choice;

    if (choice >= 1 && choice <= 3) {
        cout << "Enter distance (feet): ";
        cin >> distance;

        if (distance < 0) {
            cout << "Error: Distance cannot be negative.";
            return 0;
        }

        switch (choice) {
            case 1:
                time = distance / air;
                cout << fixed << setprecision(4);
                cout << "Time taken in Air: " << time << " seconds\n";
                break;
            case 2:
                time = distance / water;
                cout << fixed << setprecision(4);
                cout << "Time taken in Water: " << time << " seconds\n";
                break;
            case 3:
                time = distance / steel;
                cout << fixed << setprecision(4);
                cout << "Time taken in Steel: " << time << " seconds\n";
                break;
        }
    } else {
        cout << "Invalid input! Please choose 1, 2, or 3.";
    }

    return 0;
}

TASK 8:
#code here #include <iostream>
using namespace std;

int main() {
    int a, b, c;

    // Input three numbers
    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    // Follow the flowchart logic
    if (a > b) {
        if (a > c) {
            cout << "a is the largest: " << a << endl;
        } else {
            cout << "c is the largest: " << c << endl;
        }
    } else {
        if (b > c) {
            cout << "b is the largest: " << b << endl;
        } else {
            cout << "c is the largest: " << c << endl;
        }
    }

    return 0;
}
















 





