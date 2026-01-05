
 #include <bits/stdc++.h>
 using namespace std;

void adminRole();
bool adminRegister();
bool adminLogin();
void adminPannel();
void addproduct();
void viewProducts();
void clearInputBuffer();
void searchProduct();
void editProduct();
void deleteProduct();
void filterProducts();
void viewDailySalesReport();
void viewFeedbacks();
void addCoupon();
void viewCoupons();
void deactivateCoupon();
void analyticsDashboard();

void customerRole();
bool customerRegister();
bool customerLogin();
void customerPanel();
void addToCart();
void viewCart();
void removeFromCart();
void checkout();
void viewOrderHistory();
void submitFeedback();
double applyCoupon(double totalAmount);
string toLowerCase(string s) {
    for (char &c : s) c = tolower(c);
    return s;
}
string currentCustomer = "";
void mainMenu(){
    int choice;
    cout << "==================================" << endl;
    cout << "   Welcome to Online Shopping     " << endl;
    cout << "==================================" << endl;
    cout << "1. I am a Customer" << endl;
    cout << "2. I am the Admin" << endl;
    cout << "Enter your role: ";
    cin >> choice;
    switch (choice) {
        case 1:
            customerRole();
            break;
        case 2:
            adminRole();
            break;
        default:
            cout << "Invalid choice!" << endl;
    }

}
int main() {
    mainMenu();
    return 0;
}
void clearInputBuffer() {
    cin.clear();
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
}
void adminRole() {
    while (true) {
        int choice;
        cout << "\n----------- Admin Menu -----------" << endl;
        cout << "1. Admin Registration" << endl;
        cout << "2. Admin Login" << endl;
        cout << "3. Exit" << endl;
        cout << "Enter your choice: ";
        cin >> choice;
        clearInputBuffer();
        switch (choice) {
            case 1:
                if (adminRegister()) {
                    cout << "You can now login." << endl;
                }
                break;
            case 2:
                if (adminLogin()) {
                    adminPannel();
                }
                break;
            case 3:
                cout << "Returning to main menu...\n";
                mainMenu();
                return;
            default:
                cout << "Invalid choice!" << endl;
        }
    }
}
bool adminRegister() {
    string username, password;
    cout << "\n----------- Admin Registration -----------" << endl;
    cout << "Enter username: ";
    cin >> username;
    while (true) {
        cout << "Set password (must be > 5 characters): ";
        cin >> password;
        if (password.length() > 5) break;
        cout << "Password too short! Must be more than 5 characters.\n";
    }
    clearInputBuffer();
    ifstream check("admin.txt");
    if (check.good()) {
        cout << "Admin already exists! Only one admin allowed." << endl;
        return false;
    }
    ofstream file("admin.txt");
    if (!file) {
        cout << "Error creating admin.txt!" << endl;
        return false;
    }
    file << username << endl << password << endl;
    file.close();
    cout << "Admin Registration Successful!\n";
    return true;
}
bool adminLogin() {
    string username, password, fileuser, filepass;
    cout << "\n----------- Admin Login -----------" << endl;
    cout << "Enter username: ";
    cin >> username;
    cout << "Enter password: ";
    cin >> password;
    clearInputBuffer();
    ifstream file("admin.txt");
    if (!file) {
        cout << "No admin registered yet! Please register first.\n";
        return false;
    }
    getline(file, fileuser);
    getline(file, filepass);
    file.close();
    if (username == fileuser && password == filepass) {
        cout << "Login Successful! Welcome, " << username << "!\n";
        return true;
    } else {
        cout << "Invalid username or password!\n";
        return false;
    }
}
void adminPannel() {
    while (true) {
        int choice;
        cout << "\n=========== Admin Panel ===========" << endl;
        cout << "1. Add Product" << endl;
        cout << "2. View Products" << endl;
        cout << "3. Search Product" << endl;
        cout << "4. Edit Product" << endl;
        cout << "5. Delete Product" <<endl;
        cout << "6. Filter Products"<<endl;
        cout << "7. View Daily selse report"<<endl;
        cout << "8. View Customer Feedback" << endl;
        cout << "9. Add Coupon" << endl;
        cout << "10. View Coupons" << endl;
        cout << "11. Deactivate Coupon" << endl;
        cout << "12. View Analytics Dashboard" << endl;
        cout << "13. Logout" << endl;
        cout << "Enter choice: ";
        cin >> choice;
        clearInputBuffer();
        switch (choice) {
            case 1:
                addproduct();
                break;
            case 2:
                viewProducts();
                break;
            case 3:
                searchProduct();
                break;
            case 4:
                editProduct();
                break;
            case 5:
                deleteProduct();
                break;
            case 6:
                filterProducts();
                break;
            case 7:
                viewDailySalesReport();
                break;
            case 8:
                viewFeedbacks();
                break;
            case 9:
                addCoupon();
                break;
            case 10:
                viewCoupons();
                break;
            case 11:
                deactivateCoupon();
                break;
            case 12:
                analyticsDashboard();
                break;
            case 13:
                cout << "Logged out successfully!\n";
                return;
            default:
                cout << "Invalid choice!\n";
        }
    }
}
void addproduct() {
    int id, stock;
    string name, category;
    double price;
    cout << "\n----------- Add New Product -----------" << endl;
    cout << "Enter Product ID: ";
    cin >> id;
    clearInputBuffer();
    cout << "Enter Product Name: ";
    getline(cin, name);
    cout << "Enter Product Stock: ";
    cin >> stock;
    cout << "Enter Product Price: ";
    cin >> price;
    clearInputBuffer();
    cout << "Enter Product Category: ";
    getline(cin, category);
    ofstream file("products.txt", ios::app);
    if (!file) {
        cout << "Error opening products.txt!\n";
        return;
    }
    file << id << "|" << name << "|" << stock << "|" << price << "|" << category << endl;
    file.close();
    cout << "Product added successfully!\n";
}
void viewProducts() {
    ifstream file("products.txt");
    cout << "\n================== All Products ===================\n";
    if (!file) {
        cout << "No products found !!" << endl;
        return;
    }
    string line;
    bool hasProduct = false;
    cout << left << setw(5) << "ID"
         << setw(15) << "Name"
         << setw(8) << "Stock"
         << setw(12) << "Price(BDT)"
         << "Category" << endl;
    cout << "----------------------------------------------------" << endl;
    while (getline(file, line)) {
        hasProduct = true;
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        int id = stoi(line.substr(0, p1));
        string name = line.substr(p1 + 1, p2 - p1 - 1);
        int stock = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        double price = stod(line.substr(p3 + 1, p4 - p3 - 1));
        string category = line.substr(p4 + 1);
        cout << left << setw(5) << id
             << setw(15) << name
             << setw(8) << stock
             << setw(12) << price
             << category << endl;
    }
    if (!hasProduct) {
        cout << "No products available !!" << endl;
    }
    file.close();
}
void searchProduct() {
    cout << "\n============ Search Product ============\n";
    cout << "Enter product name to search : ";
    string key;
    getline(cin, key);
    if (key.empty()) {
        cout << "Search keyword cannot be empty !!" << endl;
        return;
    }
    string lowKey = toLowerCase(key);
    ifstream file("products.txt");
    if (!file) {
        cout << "No products found!" << endl;
        return;
    }
    string line;
    bool found = false;
    cout << "\nResults:\n";
    cout << left << setw(5) << "ID"
         << setw(15) << "Name"
         << setw(8) << "Stock"
         << setw(12) << "Price(BDT)"
         << "Category" << endl;
    cout << "--------------------------------------------------------" << endl;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        int id = stoi(line.substr(0, p1));
        string name = line.substr(p1 + 1, p2 - p1 - 1);
        int stock = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        double price = stod(line.substr(p3 + 1, p4 - p3 - 1));
        string category = line.substr(p4 + 1);
        string nameLower = toLowerCase(name);
        if (nameLower.find(lowKey) != string::npos) {
            found = true;
            cout << left << setw(5) << id
                 << setw(15) << name
                 << setw(8) << stock
                 << setw(12) << price
                 << category << endl;
        }
    }
    if (!found) {
        cout << "No matching products found!!" << endl;
    }
    file.close();
}
void editProduct() {
    viewProducts();
    cout << "\nEnter Product ID to edit: ";
    int targetID;
    cin >> targetID;
    clearInputBuffer();
    ifstream file("products.txt");
    if (!file) {
        cout << "No products found!\n";
        return;
    }
    ofstream temp("temp.txt");
    if (!temp) {
        cout << "Error creating temporary file!\n";
        return;
    }
    string line;
    bool edited = false;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        int id = stoi(line.substr(0, p1));
        string name = line.substr(p1 + 1, p2 - p1 - 1);
        string stock = line.substr(p2 + 1, p3 - p2 - 1);
        string price = line.substr(p3 + 1, p4 - p3 - 1);
        string category = line.substr(p4 + 1);
        if (id == targetID) {
            edited = true;
            cout << "\nEditing Product (ID: " << id << ")\n";
            string input;
            cout << "Current Name: " << name << "\nNew Name (Press ENTER to keep old): ";
            getline(cin, input);
            if (!input.empty()) name = input;
            cout << "Current Stock: " << stock << "\nNew Stock (Press ENTER to keep old): ";
            getline(cin, input);
            if (!input.empty()) stock = input;
            cout << "Current Price: " << price << "\nNew Price (Press ENTER to keep old): ";
            getline(cin, input);
            if (!input.empty()) price = input;
            cout << "Current Category: " << category << "\nNew Category (Press ENTER to keep old): ";
            getline(cin, input);
            if (!input.empty()) category = input;
            temp << id << "|" << name << "|" << stock << "|" << price << "|" << category << endl;
        }
        else {
            temp << line << endl;
        }
    }
    file.close();
    temp.close();
    if (edited) {
        remove("products.txt");
        rename("temp.txt", "products.txt");
        cout << "Product updated successfully!\n";
    } else {
        remove("temp.txt");
        cout << "Product ID not found!\n";
    }
}
void deleteProduct() {
    viewProducts();
    cout << "\nEnter Product ID to delete: ";
    int targetID;
    cin >> targetID;
    clearInputBuffer();
    ifstream file("products.txt");
    if (!file) {
        cout << "No products found!\n";
        return;
    }
    ofstream temp("temp.txt");
    if (!temp) {
        cout << "Error creating temporary file!\n";
        return;
    }
    string line;
    bool deleted = false;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        int id = stoi(line.substr(0, p1));
        if (id == targetID) {
            deleted = true;
            cout << "Deleting product ID: " << id << endl;
            continue;
        }
        temp << line << endl;
    }
    file.close();
    temp.close();
    if (deleted) {
        remove("products.txt");
        rename("temp.txt", "products.txt");
        cout << "Product deleted successfully!\n";
    } else {
        remove("temp.txt");
        cout << "Product ID not found!\n";
    }
}
void filterProducts() {
    cout << "\n=========== Filter Products ===========\n";
    cout << "1. Filter by Category only\n";
    cout << "2. Filter by Price Range only\n";
    cout << "3. Filter by Category + Price Range\n";
    cout << "Enter your choice: ";
    int choice;
    cin >> choice;
    clearInputBuffer();
    ifstream file("products.txt");
    if (!file) {
        cout << "No products found!\n";
        return;
    }
    string line;
    bool found = false;
    string categoryKey;
    string lowCategory;
    double minP = 0, maxP = 0;
    if (choice == 1) {
        cout << "Enter category: ";
        getline(cin, categoryKey);
        lowCategory = toLowerCase(categoryKey);
        cout << "\nFiltered Results:\n";
        cout << left << setw(5) << "ID"
            << setw(15) << "Name"
            << setw(8) << "Stock"
            << setw(12) << "Price"
            << "Category" << endl;
        cout << "----------------------------------------------------\n";
    }
    else if (choice == 2) {
        cout << "Enter minimum price: ";
        cin >> minP;
        cout << "Enter maximum price: ";
        cin >> maxP;
        clearInputBuffer();
        cout << "\nFiltered Results:\n";
        cout << left << setw(5) << "ID"
            << setw(15) << "Name"
            << setw(8) << "Stock"
            << setw(12) << "Price"
            << "Category" << endl;
        cout << "----------------------------------------------------\n";

    }
    else if (choice == 3) {
        cout << "Enter category: ";
        getline(cin, categoryKey);
        lowCategory = toLowerCase(categoryKey);
        cout << "Enter minimum price: ";
        cin >> minP;
        cout << "Enter maximum price: ";
        cin >> maxP;
        clearInputBuffer();
        cout << "\nFiltered Results:\n";
        cout << left << setw(5) << "ID"
            << setw(15) << "Name"
            << setw(8) << "Stock"
            << setw(12) << "Price"
            << "Category" << endl;
        cout << "----------------------------------------------------\n";
    }
    else {
        cout << "Invalid choice!\n";
        return;
    }
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        int id = stoi(line.substr(0, p1));
        string name = line.substr(p1 + 1, p2 - p1 - 1);
        int stock = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        double price = stod(line.substr(p3 + 1, p4 - p3 - 1));
        string category = line.substr(p4 + 1);
        string catLower = toLowerCase(category);
        bool match = false;
        if (choice == 1) {
            if (catLower == lowCategory)
                match = true;
        }
        else if (choice == 2) {
            if (price >= minP && price <= maxP)
                match = true;
        }
        else if (choice == 3) {
            if (catLower == lowCategory && price >= minP && price <= maxP)
                match = true;
        }
        if (match) {
            found = true;
            cout << left << setw(5) << id
                 << setw(15) << name
                 << setw(8) << stock
                 << setw(12) << price
                 << category << endl;
        }
    }
    if (!found) {
        cout << "No products match your filter criteria!" << endl;
    }

    file.close();
}
void viewDailySalesReport() {
    cout << "\n=========== Daily Sales Report ===========" << endl;
    string dateKey;
    cout << "Enter date (YYYY-MM-DD): ";
    getline(cin, dateKey);
    double totalRevenue = 0;
    int totalOrders = 0;
    ifstream customerFile("customers.txt");
    if (!customerFile) {
        cout << "No customers found!\n";
        return;
    }
    string line;
    while (getline(customerFile, line)) {
        size_t p = line.find("|");
        string username = line.substr(0, p);
        string orderFileName = "orders_" + username + ".txt";
        ifstream orders(orderFileName);
        if (!orders)
            continue;
        string orderLine;
        bool dateMatched = false;
        while (getline(orders, orderLine)) {
            if (orderLine.find("Order Date:") != string::npos &&
                orderLine.find(dateKey) != string::npos) {
                dateMatched = true;
                totalOrders++;
            }
            if (dateMatched && orderLine.find("Total:") != string::npos) {
                size_t pos = orderLine.find("Total:");
                string amount = orderLine.substr(pos + 6);
                totalRevenue += stod(amount);
                dateMatched = false;
            }
        }
        orders.close();
    }
    customerFile.close();
    cout << "\n-------- Sales Summary --------\n";
    cout << "Date          : " << dateKey << endl;
    cout << "Total Orders  : " << totalOrders << endl;
    cout << "Total Revenue : " << totalRevenue << " BDT\n";
    cout << "--------------------------------\n";
}
void viewFeedbacks() {
    ifstream file("feedback.txt");
    cout << "\n=========== Customer Feedbacks ===========" << endl;
    if (!file) {
        cout << "No feedbacks found!\n";
        return;
    }
    string line;
    while (getline(file, line)) {
        cout << line << endl;
    }
    file.close();
}
void addCoupon() {
    string code, type, status;
    double value, minPurchase;
    cout << "\n=========== Add Coupon ===========" << endl;
    cout << "Coupon Code: ";
    cin >> code;
    cout << "Type (PERCENT / FLAT): ";
    cin >> type;
    cout << "Value: ";
    cin >> value;
    cout << "Minimum Purchase: ";
    cin >> minPurchase;
    status = "ACTIVE";
    clearInputBuffer();
    ofstream file("coupons.txt", ios::app);
    file << code << "|" << type << "|" << value
         << "|" << minPurchase << "|" << status << endl;
    file.close();
    cout << "Coupon added successfully!\n";
}
void viewCoupons() {
    ifstream file("coupons.txt");
    cout << "\n=========== Available Coupons ===========" << endl;
    if (!file) {
        cout << "No coupons found!\n";
        return;
    }
    cout << left
         << setw(12) << "CODE"
         << setw(10) << "TYPE"
         << setw(8) << "VALUE"
         << setw(15) << "MIN PURCHASE"
         << "STATUS" << endl;
    cout << "--------------------------------------------------\n";
    string line;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        cout << left
             << setw(12) << line.substr(0, p1)
             << setw(10) << line.substr(p1 + 1, p2 - p1 - 1)
             << setw(8) << line.substr(p2 + 1, p3 - p2 - 1)
             << setw(15) << line.substr(p3 + 1, p4 - p3 - 1)
             << line.substr(p4 + 1) << endl;
    }
    file.close();
}
void deactivateCoupon() {
    viewCoupons();
    cout << "\nEnter Coupon Code to deactivate: ";
    string targetCode;
    cin >> targetCode;
    clearInputBuffer();
    ifstream file("coupons.txt");
    if (!file) {
        cout << "No coupons found!\n";
        return;
    }
    ofstream temp("temp_coupons.txt");
    if (!temp) {
        cout << "Error creating temporary file!\n";
        return;
    }
    string line;
    bool deactivated = false;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        string code = line.substr(0, p1);
        string type = line.substr(p1 + 1, p2 - p1 - 1);
        string value = line.substr(p2 + 1, p3 - p2 - 1);
        string minP = line.substr(p3 + 1, p4 - p3 - 1);
        string status = line.substr(p4 + 1);
        if (code == targetCode) {
            status = "INACTIVE";
            deactivated = true;
        }
        temp << code << "|" << type << "|" << value
             << "|" << minP << "|" << status << endl;
    }
    file.close();
    temp.close();
    if (deactivated) {
        remove("coupons.txt");
        rename("temp_coupons.txt", "coupons.txt");
        cout << "Coupon deactivated successfully!\n";
    } else {
        remove("temp_coupons.txt");
        cout << "Coupon code not found!\n";
    }
}
void analyticsDashboard() {
    cout << "\n=========== ANALYTICS DASHBOARD ===========" << endl;
    ifstream productFile("products.txt");
    int totalProducts = 0;
    string line;
    while (getline(productFile, line))
        totalProducts++;
    productFile.close();
    ifstream customerFile("customers.txt");
    int totalCustomers = 0;
    while (getline(customerFile, line))
        totalCustomers++;
    customerFile.close();
    double totalRevenue = 0;
    int totalOrders = 0;
    ifstream customers("customers.txt");
    while (getline(customers, line)) {
        size_t p = line.find("|");
        string username = line.substr(0, p);
        ifstream orders("orders_" + username + ".txt");
        if (!orders)
            continue;
        string orderLine;
        while (getline(orders, orderLine)) {
            if (orderLine.find("Total:") != string::npos) {
                size_t pos = orderLine.find("Total:");
                double amount = stod(orderLine.substr(pos + 6));
                totalRevenue += amount;
                totalOrders++;
            }
        }
        orders.close();
    }
    customers.close();
    cout << left << setw(30) << "Total Products:" << totalProducts << endl;
    cout << left << setw(30) << "Total Customers:" << totalCustomers << endl;
    cout << left << setw(30) << "Total Orders:" << totalOrders << endl;
    cout << left << setw(30) << "Total Revenue:" << totalRevenue << " BDT\n";
    cout << "==========================================\n";
}

void customerRole() {
    while (true) {
        int choice;
        cout << "\n----------- Customer Menu -----------" << endl;
        cout << "1. Customer Registration" << endl;
        cout << "2. Customer Login" << endl;
        cout << "3. Exit" << endl;
        cout << "Enter your choice: ";
        cin >> choice;
        clearInputBuffer();
        switch (choice) {
            case 1:
                customerRegister();
                break;
            case 2:
                if (customerLogin()) {
                    customerPanel();
                }
                break;

            case 3:
                cout << "Returning to main menu...\n";
                mainMenu();
                return;
            default:
                cout << "Invalid choice!" << endl;
        }
    }
}
bool customerRegister() {
    string username, password;
    cout << "\n----------- Customer Registration -----------" << endl;
    cout << "Enter username: ";
    cin >> username;
    while (true) {
        cout << "Set password (must be > 5 characters): ";
        cin >> password;
        if (password.length() > 5) break;
        cout << "Password too short! Must be more than 5 characters.\n";
    }
    clearInputBuffer();
    ifstream check("customers.txt");
    string line;
    while (getline(check, line)) {
        size_t p = line.find("|");
        string user = line.substr(0, p);
        if (user == username) {
            cout << "Username already taken! Try another.\n";
            return false;
        }
    }
    check.close();
    ofstream file("customers.txt", ios::app);
    if (!file) {
        cout << "Error opening customers.txt!\n";
        return false;
    }
    file << username << "|" << password << endl;
    file.close();
    cout << "Customer Registration Successful!\n";
    return true;
}
bool customerLogin() {
    string username, password;
    cout << "\n----------- Customer Login -----------" << endl;
    cout << "Enter username: ";
    cin >> username;
    cout << "Enter password: ";
    cin >> password;
    clearInputBuffer();
    ifstream file("customers.txt");
    if (!file) {
        cout << "No customers registered yet!\n";
        return false;
    }
    string line;
    while (getline(file, line)) {
        size_t p = line.find("|");
        string user = line.substr(0, p);
        string pass = line.substr(p + 1);
        if (username == user && password == pass) {
            cout << "Login Successful! Welcome, " << username << "!\n";
            currentCustomer = username;
            return true;
        }
    }
    cout << "Invalid username or password!\n";
    return false;
}
void customerPanel() {
    while (true) {
        int choice;
        cout << "\n=========== Customer Panel ===========" << endl;
        cout << "1. View All Products" << endl;
        cout << "2. Search product" << endl;
        cout << "3. Filter Products" << endl;
        cout << "4. Add to Cart" << endl;
        cout << "5. View Cart" << endl;
        cout << "6. Remove from Cart" << endl;
        cout << "7. Order Hitory" << endl;
        cout << "8. Checkout" << endl;
        cout << "9. Submit Feedback" << endl;
        cout << "... " << endl;
        cout << "10. Logout" << endl;
        cout << "Enter choice: ";
        cin >> choice;
        clearInputBuffer();
        switch (choice) {
            case 1:
                viewProducts();
                break;
            case 2:
                searchProduct();
                break;
            case 3:
                filterProducts();
                break;
            case 5:
                viewCart();
                break;
            case 4:
                addToCart();
                break;
            case 6:
                removeFromCart();
                break;
            case 7:
                viewOrderHistory();
                break;
            case 8:
                checkout();
                break;
            case 9:
                submitFeedback();
                break;
            case 10:
                cout << "Logged out!\n";
                return;
            default:
                cout << "Invalid choice!\n";
        }
    }
}
void addToCart() {
    if (currentCustomer == "") {
        cout << "Error: No customer logged in!" << endl;
        return;
    }
    int id, qty;
    viewProducts();
    cout << "Enter Product ID to add: ";
    cin >> id;
    cout << "Enter Quantity: ";
    cin >> qty;
    clearInputBuffer();
    ifstream file("products.txt");
    if (!file) {
        cout << "Product database not found!" << endl;
        return;
    }
    string line;
    bool productFound = false;
    int stock = 0;
    double price;
    string name;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        int pid = stoi(line.substr(0, p1));
        if (pid == id) {
            productFound = true;
            name = line.substr(p1 + 1, p2 - p1 - 1);
            stock = stoi(line.substr(p2 + 1, p3 - p2 - 1));
            price = stod(line.substr(p3 + 1, p4 - p3 - 1));
            break;
        }
    }
    file.close();
    if (!productFound) {
        cout << "Product not found!" << endl;
        return;
    }
    if (qty <= 0) {
        cout << "Invalid quantity!" << endl;
        return;
    }
    string cartFile = "cart_" + currentCustomer + ".txt";
    ifstream cartIn(cartFile);
    ofstream tempOut("temp_cart.txt");
    bool foundInCart = false;
    while (getline(cartIn, line)) {
        size_t p = line.find("|");
        int cid = stoi(line.substr(0, p));
        int cqty = stoi(line.substr(p + 1));
        if (cid == id) {
            foundInCart = true;
            int newQty = cqty + qty;
            if (newQty > stock) {
                cout << "Not enough stock! Only "
                     << stock - cqty << " more can be added.\n";
                tempOut << cid << "|" << cqty << endl;
            } else {
                tempOut << cid << "|" << newQty << endl;
                cout << "Cart updated! Total quantity: " << newQty << endl;
            }
        } else {
            tempOut << cid << "|" << cqty << endl;
        }
    }
    cartIn.close();
    if (!foundInCart) {
        if (qty > stock) {
            cout << "Not enough stock available!\n";
        } else {
            tempOut << id << "|" << qty << endl;
            cout << "Product added to cart successfully!\n";
        }
    }
    tempOut.close();
    remove(cartFile.c_str());
    rename("temp_cart.txt", cartFile.c_str());
}
void viewCart() {
    if (currentCustomer == "") {
        cout << "Error: No customer logged in!" << endl;
        return;
    }
    string cartFile = "cart_" + currentCustomer + ".txt";
    ifstream cart(cartFile);
    cout << "\n========================== Your Cart ==========================\n";
    if (!cart) {
        cout << "Your cart is empty!\n";
        return;
    }
    string line;
    bool hasProduct = false;
    double grandTotal = 0;
    cout << left
         << setw(5) << "ID"
         << setw(20) << "Name"
         << setw(10) << "Price"
         << setw(6) << "Qty"
         << setw(15) << "Category"
         << setw(12) << "Total"
         << endl;
    cout << "---------------------------------------------------------------\n";
    while (getline(cart, line)) {
        hasProduct = true;
        size_t pos = line.find("|");
        int cartID = stoi(line.substr(0, pos));
        int cartQty = stoi(line.substr(pos + 1));
        ifstream productFile("products.txt");
        string pLine;
        bool productFound = false;
        while (getline(productFile, pLine)) {
            size_t p1 = pLine.find("|");
            size_t p2 = pLine.find("|", p1 + 1);
            size_t p3 = pLine.find("|", p2 + 1);
            size_t p4 = pLine.find("|", p3 + 1);
            int pid = stoi(pLine.substr(0, p1));
            if (pid == cartID) {
                productFound = true;
                string name = pLine.substr(p1 + 1, p2 - p1 - 1);
                int stock = stoi(pLine.substr(p2 + 1, p3 - p2 - 1));
                double price = stod(pLine.substr(p3 + 1, p4 - p3 - 1));
                string category = pLine.substr(p4 + 1);
                double total = price * cartQty;
                grandTotal += total;
                cout << left
                     << setw(5) << pid
                     << setw(20) << name
                     << setw(10) << price
                     << setw(6) << cartQty
                     << setw(15) << category
                     << setw(12) << total
                     << endl;
                break;
            }
        }
        productFile.close();
    }
    if (!hasProduct) {
        cout << "Your cart is empty!\n";
    } else {
        cout << "---------------------------------------------------------------\n";
        cout << "Grand Total: " << grandTotal << " BDT\n";
    }
    cart.close();
}
void removeFromCart() {
    if (currentCustomer == "") {
        cout << "Error: No customer logged in!" << endl;
        return;
    }
    viewCart();
    cout << "\nEnter Product ID to remove: ";
    int removeID;
    cin >> removeID;
    clearInputBuffer();
    string cartFile = "cart_" + currentCustomer + ".txt";
    ifstream cart(cartFile);
    ofstream temp("temp_cart.txt");
    string line;
    bool removed = false;
    while (getline(cart, line)) {
        size_t p = line.find("|");
        int pid = stoi(line.substr(0, p));

        if (pid == removeID) {
            removed = true;
            continue;
        }
        temp << line << endl;
    }
    cart.close();
    temp.close();
    remove(cartFile.c_str());
    rename("temp_cart.txt", cartFile.c_str());
    if (removed)
        cout << "Product removed from cart!\n";
    else
        cout << "Product ID not found in cart!\n";
}
double applyCoupon(double totalAmount) {
    char choice;
    cout << "Apply coupon? (y/n): ";
    cin >> choice;
    if (choice != 'y' && choice != 'Y') {
        return totalAmount;
    }
    string code;
    cout << "Enter coupon code: ";
    cin >> code;
    ifstream file("coupons.txt");
    if (!file) {
        cout << "No coupons available!\n";
        return totalAmount;
    }
    string line;
    while (getline(file, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        string cCode = line.substr(0, p1);
        string type = line.substr(p1 + 1, p2 - p1 - 1);
        double value = stod(line.substr(p2 + 1, p3 - p2 - 1));
        double minPurchase = stod(line.substr(p3 + 1, p4 - p3 - 1));
        string status = line.substr(p4 + 1);
        if (cCode == code && status == "ACTIVE") {
            if (totalAmount < minPurchase) {
                cout << "Minimum purchase not met!\n";
                return totalAmount;
            }
            double discount = 0;
            if (type == "PERCENT")
                discount = totalAmount * value / 100;
            else if (type == "FLAT")
                discount = value;
            double finalAmount = totalAmount - discount;
            cout << "Coupon applied! Discount: " << discount << " BDT\n";
            return finalAmount;
        }
    }
    cout << "Invalid coupon code!\n";
    return totalAmount;
}
void checkout() {
    if (currentCustomer == "") {
        cout << "Login first!" << endl;
        return;
    }
    string cartFile = "cart_" + currentCustomer + ".txt";
    ifstream cart(cartFile);
    if (!cart) {
        cout << "Your cart is empty!" << endl;
        return;
    }
    struct CartItem {
        int id;
        int qty;
    };
    vector<CartItem> cartItems;
    string line;
    while (getline(cart, line)) {
        size_t p = line.find("|");
        CartItem c;
        c.id = stoi(line.substr(0, p));
        c.qty = stoi(line.substr(p + 1));
        cartItems.push_back(c);
    }
    cart.close();
    struct Product {
        int id;
        string name;
        int stock;
        double price;
        string category;
    };
    vector<Product> products;
    ifstream pf("products.txt");
    while (getline(pf, line)) {
        size_t p1 = line.find("|");
        size_t p2 = line.find("|", p1 + 1);
        size_t p3 = line.find("|", p2 + 1);
        size_t p4 = line.find("|", p3 + 1);
        Product p;
        p.id = stoi(line.substr(0, p1));
        p.name = line.substr(p1 + 1, p2 - p1 - 1);
        p.stock = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        p.price = stod(line.substr(p3 + 1, p4 - p3 - 1));
        p.category = line.substr(p4 + 1);
        products.push_back(p);
    }
    pf.close();
    double grandTotal = 0;
    cout << "\n============== BILL ==============\n";
    for (auto &c : cartItems) {
        for (auto &p : products) {
            if (p.id == c.id) {

                if (c.qty > p.stock) {
                    cout << "Not enough stock for " << p.name << endl;
                    return;
                }

                double itemTotal = p.price * c.qty;
                grandTotal += itemTotal;

                cout << p.name << " x " << c.qty
                     << " = " << itemTotal << " BDT\n";
            }
        }
    }
    cout << "----------------------------------\n";
    cout << "Grand Total: " << grandTotal << " BDT\n";
    grandTotal = applyCoupon(grandTotal);
    cout << "Final Payable Amount: " << grandTotal << " BDT\n";
    char confirm;
    cout << "Confirm checkout? (y/n): ";
    cin >> confirm;
    if (confirm != 'y' && confirm != 'Y') {
        cout << "Checkout cancelled.\n";
        return;
    }
    time_t now = time(0);
    tm *ltm = localtime(&now);
    ofstream history("orders_" + currentCustomer + ".txt", ios::app);
    history << "Order Date: "
            << 1900 + ltm->tm_year << "-"
            << setw(2) << setfill('0') << 1 + ltm->tm_mon << "-"
            << setw(2) << setfill('0') << ltm->tm_mday << " "
            << setw(2) << setfill('0') << ltm->tm_hour << ":"
            << setw(2) << setfill('0') << ltm->tm_min << "\n";
    history << "-------------------------------------\n";
    for (auto &c : cartItems) {
        for (auto &p : products) {
            if (p.id == c.id) {
                history << p.name
                        << " x " << c.qty
                        << " = " << p.price * c.qty
                        << " BDT\n";
            }
        }
    }
    history << "-------------------------------------\n";
    history << "Total: " << grandTotal << " BDT\n";
    history << "=====================================\n\n";
    history.close();
    ofstream temp("temp.txt");
    for (auto &p : products) {
        int purchasedQty = 0;
        for (auto &c : cartItems) {
            if (c.id == p.id)
                purchasedQty = c.qty;
        }
        temp << p.id << "|"
             << p.name << "|"
             << (p.stock - purchasedQty) << "|"
             << p.price << "|"
             << p.category << endl;
    }
    temp.close();
    remove("products.txt");
    rename("temp.txt", "products.txt");
    remove(cartFile.c_str());
    cout << "\nCheckout successful! Order saved.\n";
}
void viewOrderHistory() {
    if (currentCustomer == "") {
        cout << "Please login first!\n";
        return;
    }
    string historyFile = "orders_" + currentCustomer + ".txt";
    ifstream file(historyFile);
    cout << "\n=========== Your Order History ===========\n";
    if (!file) {
        cout << "No order history found!\n";
        return;
    }
    string line;
    bool hasOrders = false;
    while (getline(file, line)) {
        hasOrders = true;
        cout << line << endl;
    }
    if (!hasOrders) {
        cout << "You have not placed any orders yet.\n";
    }
    file.close();
}
void submitFeedback() {
    if (currentCustomer == "") {
        cout << "Please login first!\n";
        return;
    }
    cout << "\n=========== Submit Feedback ===========" << endl;
    cout << "Write your feedback (single line):\n";
    string feedback;
    getline(cin, feedback);
    if (feedback.empty()) {
        cout << "Feedback cannot be empty!\n";
        return;
    }
    time_t now = time(0);
    tm *ltm = localtime(&now);
    ofstream file("feedback.txt", ios::app);
    file << "====================================\n";
    file << "Customer: " << currentCustomer << endl;
    file << "Date: "
         << 1900 + ltm->tm_year << "-"
         << setw(2) << setfill('0') << 1 + ltm->tm_mon << "-"
         << setw(2) << setfill('0') << ltm->tm_mday << " "
         << setw(2) << setfill('0') << ltm->tm_hour << ":"
         << setw(2) << setfill('0') << ltm->tm_min << endl;
    file << "Feedback:\n" << feedback << endl;
    file << "====================================\n\n";
    file.close();
    cout << "Thank you for your feedback!\n";
}
