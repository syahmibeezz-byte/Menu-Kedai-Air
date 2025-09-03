# Menu-Kedai-Air
#include <iostream>
#include <cmath>
using namespace std;

int main (){
	
	cout <<   "-----------------------------" << endl;
	cout <<   "|   WELCOME TO CAFE SALEH    |"     << endl; 
	cout <<    "-----------------------------" << endl;
	cout <<   " WE SERVE YOU SOME DRINKS HERE " << endl;
	cout << "  ______________________________" << endl;
	cout << " | DRINK | HOT (RM) | COLD (RM) | " << endl;
	cout << "  =============================== " << endl;
	cout << " |  TEA  |   1.80   |   2.00    | " << endl;
	cout << "  ------------------------------- " << endl;
	cout << " | COFFEE|   2.20   |   2.50    | " << endl;
	cout << "  ------------------------------- " << endl;
	cout << " | COKLAT|   3.00   |   3.80    | " << endl;
	cout << "  _______________________________ " << endl;
	
	char DrinkType, condition, topping;
	float total;
	cout << " choose your drink (T=Tea, C=Coffee, K=Coklat)" << endl;
	cin >> DrinkType;
	cout << "Hot or Cold (H-Hot, C=Cold)";
	cin >> condition;
		if (DrinkType=='T' && condition=='H'){
			cout << "Price is = RM 1.80" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 1.80 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 1.80 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 1.80 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 1.80" << endl;
			}
			
			}
			
		if (DrinkType=='T' && condition=='C'){
			cout << "Price is = RM2.00" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 2.00 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 2.00 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 2.00 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 2.00" << endl;
			}
	}
	
		if (DrinkType=='C' && condition=='H'){
			cout << "Price is = RM2.20" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 2.20 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 2.20 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 2.20 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 2.20" << endl;
			}
		}
		
		if (DrinkType=='C' && condition=='C'){
			cout << "Price is = RM2.50" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 2.50 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 2.50 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 2.50 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 2.50" << endl;
			}
		}
		
		if (DrinkType=='K' && condition=='H'){
		
			cout << "Price is = RM3.00" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 3.00 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 3.00 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 3.00 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 3.00" << endl;
			}
	}
	
		if (DrinkType=='K' && condition=='C'){
			cout << "Price is = RM3.80" << endl;
			cout << "want to add topping ? (M-Milk, S-Sugar, I-Ice, N-No)";
			cin >> topping;
			if (topping=='M'){
				total = 3.80 + 0.80;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping=='S'){
				total = 3.80 + 0.50;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'I'){
				total = 3.80 + 0.20;
				cout << "Total: RM"<<total << endl;
			}
			else if (topping == 'N'){
				cout << "total = RM 3.80" << endl;
			
		}
}
		cout << "Thank You, Please come again :)";
		
		
		
			
			

		

			
			
			
		
		
			
	
	return 0;
}
