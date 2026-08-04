#include <iostream>
#include <filesystem>
#include <string>

using namespace std;
namespace fs = std::filesystem;

void list_files();
void create_directory();
void change_directory();

int main() {
    int choice;

    do {
        cout << "\n=================================\n";
        cout << "        FILE MANAGER MENU\n";
        cout << "=================================\n";
        cout << "Current Directory: " << fs::current_path() << endl;
        cout << "\n1. List Files\n";
        cout << "2. Create New Directory\n";
        cout << "3. Change Working Directory\n";
        cout << "4. Exit\n";
        cout << "\nEnter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                list_files();
                break;
            case 2:
                create_directory();
                break;
            case 3:
                change_directory();
                break;
            case 4:
                cout << "Exiting program...\n";
                break;
            default:
                cout << "Invalid choice. Try again.\n";
        }

    } while (choice != 4);

    return 0;
}

void list_files() {
    int choice;
    string input;

    cout << "\n--- List Files Menu ---\n";
    cout << "1. List all files\n";
    cout << "2. List files by extension\n";
    cout << "3. List files by pattern\n";
    cout << "Enter choice: ";
    cin >> choice;

    switch (choice) {
        case 1:
            for (const auto &entry : fs::directory_iterator(fs::current_path())) {
                cout << entry.path().filename() << endl;
            }
            break;

        case 2:
            cout << "Enter extension (example: .txt): ";
            cin >> input;

            for (const auto &entry : fs::directory_iterator(fs::current_path())) {
                if (entry.path().extension() == input)
                    cout << entry.path().filename() << endl;
            }
            break;

        case 3:
            cout << "Enter pattern: ";
            cin >> input;

            for (const auto &entry : fs::directory_iterator(fs::current_path())) {
                if (entry.path().filename().string().find(input) != string::npos)
                    cout << entry.path().filename() << endl;
            }
            break;

        default:
            cout << "Invalid choice.\n";
    }
}

void create_directory() {
    string dirname;

    cout << "\nEnter directory name: ";
    cin >> dirname;

    try {
        if (fs::exists(dirname)) {
            cout << "Directory already exists.\n";
        } else {
            fs::create_directory(dirname);
            cout << "Directory created successfully.\n";
        }
    } catch (...) {
        cout << "Error creating directory.\n";
    }
}

void change_directory() {
    int choice;
    string dirname;

    cout << "\n--- Change Directory ---\n";
    cout << "1. Move to parent directory\n";
    cout << "2. Move to root directory\n";
    cout << "3. Move to specific directory\n";
    cout << "Enter choice: ";
    cin >> choice;

    try {
        switch (choice) {
            case 1:
                fs::current_path(fs::current_path().parent_path());
                cout << "Current Directory: " << fs::current_path() << endl;
                break;

            case 2:
                fs::current_path(fs::current_path().root_path());
                cout << "Current Directory: " << fs::current_path() << endl;
                break;

            case 3:
                cout << "Enter directory path: ";
                cin >> dirname;

                if (fs::exists(dirname) && fs::is_directory(dirname)) {
                    fs::current_path(dirname);
                    cout << "Current Directory: " << fs::current_path() << endl;
                } else {
                    cout << "Directory does not exist.\n";
                }
                break;

            default:
                cout << "Invalid choice.\n";
        }
    } catch (...) {
        cout << "Error changing directory.\n";
    }
}
