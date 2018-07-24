#include <iostream>
#include <math.h>
#include <cstdlib>
using namespace std;

int main()

{
 int a;
 int b;
 int c;
 int x1;
 int x2;
 char resp;
    loop:
 cout << "Programa creado por Hugo."<< endl ;
 cout << "\n\n" << endl;
 cout << "Ingrese el valor de A" << endl;
 cin >> a;
 cout << "Ingrese el valor de B" << endl;
 cin >> b;
 cout << "ingrese el valor de C" << endl;
 cin >> c;
 x1 = (-b + sqrt(b * b - 4 * a * c)) / (2 * a);
 x2 = (-b - sqrt(b * b - 4 * a * c)) / (2 * a);
 cout << "El valor de x1 es:" << x1 << " El valor de x2 es:" << x2 << endl;
 cin.get();
 cin.get();
 system("cls");
 goto loop;
}

