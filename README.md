# Cr7
#1
#include <iostream>
using namespace std;

inline int MAX(int a, int b)
{
    return (a > b) ? a : b;
}

inline int MIN(int a, int b)
{
    return (a < b) ? a : b;
}

int main()
{
    int a, b, c;

    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    int largest = MAX(MAX(a, b), c);
    int smallest = MIN(MIN(a, b), c);
    int secondLargest = (a + b + c) - (largest + smallest);

    cout << "Largest: " << largest << endl;
    cout << "Smallest: " << smallest << endl;
    cout << "Second Largest: " << secondLargest << endl;

    return 0;
}
