Welcome to the bridgeDB wiki!
// test2.cpp : This file contains the 'main' function. Program execution begins and ends there.
//

#include <iostream>
#include<fstream>
#include<math.h>

using namespace std;


int char_ptr_to_int(unsigned char* c) {
	return c[0] + c[1] * 256 + c[2] * pow(256, 2) + c[3] * pow(256, 3);
}

int main()
{
	string p = "C:\\Users\\cmarisca\\Downloads\\1.bdb";
	ifstream* rf = new ifstream(p, ios::in | ios::binary);
	cout << "SIZE OUT INT: " << sizeof(long long) << endl;
	cout << "SIZE OUT bool: " << sizeof(bool) << endl;
	cout << "SIZE OUT char: " << sizeof(unsigned char) << endl;
	cout << "SIZE OUT char *: " << sizeof(char*) << endl;
	int j = 10240942;
	char* ab = (char*)& j;
	unsigned char* abc = (unsigned char*)ab;
	cout << "AB CAST char *: "  << endl;
	for (int i = 0; i < sizeof(ab); i++)
	{
		cout << (int)ab[i] << endl;
	}
	cout << "ABC CAST char *: " << endl;
	for (int i = 0; i < sizeof(abc); i++)
	{
		cout << (int)abc[i] << endl;
	}
	j = char_ptr_to_int(abc);
	cout << "GET BACK FROM CAST: " << j << endl;
	
	rf->read(ab, sizeof(int));
	cout << endl << "AB AFTER READ! " << endl;
	for (int i = 0; i < sizeof(ab); i++)
	{
		cout << (int)ab[i] << endl;
	}
	cout << endl << "ABC AFTER READ! " << endl;
	abc = (unsigned char*) ab;
	for (int i = 0; i < sizeof(abc); i++)
	{
		cout << (int)abc[i] << endl;
	}
	j = char_ptr_to_int(abc);
	cout << "NEW J: " << j << endl;
	char o = '1';
	while (o == '1') {
		bool size;
		rf->read((char*)& size, sizeof(size));
		cout << size << endl;
		cin >> o;
	}
	rf->close();
}


// Run program: Ctrl + F5 or Debug > Start Without Debugging menu
// Debug program: F5 or Debug > Start Debugging menu

// Tips for Getting Started: 
//   1. Use the Solution Explorer window to add/manage files
//   2. Use the Team Explorer window to connect to source control
//   3. Use the Output window to see build output and other messages
//   4. Use the Error List window to view errors
//   5. Go to Project > Add New Item to create new code files, or Project > Add Existing Item to add existing code files to the project
//   6. In the future, to open this project again, go to File > Open > Project and select the .sln file
