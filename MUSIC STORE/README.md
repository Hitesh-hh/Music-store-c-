# Music Store Management System

A comprehensive console-based music store management application built in C++ using Object-Oriented Programming principles. This system provides complete CRUD operations for music management, user authentication, and order processing.

## 🎵 Features

### Admin Features
- **Authentication System**: Secure admin login with credential verification
- **Music Management (CRUD Operations)**:
  - ✅ **Create**: Add new music entries to the database
  - ✅ **Read**: Search music by multiple criteria (ID, Category, Type, Name, Artist, Year)
  - ✅ **Update**: Modify existing music information
  - ✅ **Delete**: Remove music entries from the database
- **Advanced Search**: Multiple search options for efficient music discovery

### Customer Features
- **User Registration**: New customer account creation
- **Secure Login**: Customer authentication with account verification
- **Music Browsing**: View complete music catalog
- **Order Processing**: Purchase music with automatic balance deduction
- **Account Management**: View account details and balance

### Technical Features
- **File-based Data Storage**: Persistent data using text files
- **Object-Oriented Design**: Clean inheritance hierarchy
- **Error Handling**: Robust input validation and error management
- **Console UI**: Color-coded interface for better user experience

## 🏗️ Architecture

### Class Hierarchy
```
user (Base Class)
├── Admin
├── customer
    └── order
└── music_store
```

### Key Classes
- **`user`**: Base class with common user properties (ID, password, registration date)
- **`Admin`**: Inherits from user, handles admin authentication and music management
- **`customer`**: Inherits from user, manages customer accounts and authentication
- **`order`**: Inherits from customer, handles music ordering and payment processing
- **`music_store`**: Manages music catalog with full CRUD operations

## 📁 Project Structure

```
MUSIC-STORE-MANAGMENT-SYSTEM/
├── Music_Store_System.cpp    # Main application entry point
├── user.h & user.cpp         # Base user class
├── Admin.h & Admin.cpp       # Admin functionality
├── music_store.h & music_store.cpp  # Music management
├── customer.h & customer.cpp # Customer functionality
├── order.h & order.cpp       # Order processing
├── admin.txt                 # Admin credentials
├── customer.txt              # Customer database
├── music.txt                 # Music catalog
├── OOP.vcxproj              # Visual Studio project file
└── README.md                # This file
```

## 🚀 Getting Started

### Prerequisites
- C++ compiler (GCC, Clang, or Visual Studio)
- Windows OS (for system commands)

### Compilation
```bash
# Using g++
g++ -o music_store Music_Store_System.cpp user.cpp Admin.cpp music_store.cpp customer.cpp order.cpp

# Using Visual Studio
# Open OOP.vcxproj and build the solution
```

### Running the Application
```bash
./music_store
```

## 👤 User Guide

### Admin Access
- **Default Credentials**:
  - ID: `adm_100`
  - Password: `securepass`

### Sample Customer Accounts
- **Customer 1**: ID: `cu_101`, Password: `p@ss_101`
- **Customer 2**: ID: `cu_102`, Password: `p@ss_102`
- **Customer 3**: ID: `cu_103`, Password: `p@ss_103`
- **Customer 4**: ID: `cu_104`, Password: `p@ss_104`
- **Customer 5**: ID: `cu_105`, Password: `p@ss_105`

### Admin Operations
1. **Login** with admin credentials
2. **Music Store** → Choose operation:
   - Search by ID, Category, Type, Name, Artist, or Year
   - Add new music
   - Update existing music
   - Delete music entries

### Customer Operations
1. **Register** new account or **Login** with existing credentials
2. **Browse Music** catalog
3. **Place Orders** by selecting music IDs
4. **Automatic Payment** processing with balance deduction

## 💾 Data Storage

### File Formats
- **`admin.txt`**: Admin credentials (ID, Password, Date, Name, Email)
- **`customer.txt`**: Customer database (ID, Password, Date, Name, Address, Email, Credit, Balance)
- **`music.txt`**: Music catalog (ID, Category, Type, Name, Artist, Year)

### Data Structure
Each record is stored on separate lines for easy parsing and maintenance.

## 🔧 Technical Implementation

### Key Features
- **Inheritance**: Proper use of OOP inheritance for code reusability
- **Encapsulation**: Private data members with public interfaces
- **File I/O**: Comprehensive file handling for data persistence
- **Dynamic Arrays**: Efficient memory management for data processing
- **String Manipulation**: Custom functions for data formatting

### Error Handling
- File operation validation
- Input validation and sanitization
- Graceful error messages and program termination

## 🎯 Learning Objectives

This project demonstrates:
- **Object-Oriented Programming** concepts
- **C++ File Handling** operations
- **Class Inheritance** and **Polymorphism**
- **Data Structures** and **Algorithms**
- **Console Application** development
- **User Interface** design principles

## 📝 Code Quality

- **Modular Design**: Separate classes for different functionalities
- **Clean Code**: Well-documented functions and classes
- **Consistent Naming**: Clear and descriptive variable/function names
- **Error Prevention**: Input validation and error handling

## 🤝 Contributing

This is a learning project demonstrating C++ OOP concepts. Feel free to:
- Report bugs or issues
- Suggest improvements
- Fork and modify for educational purposes

## 📄 License

This project is created for educational purposes and portfolio demonstration.

---

**Developed with ❤️ using C++ and Object-Oriented Programming principles**
