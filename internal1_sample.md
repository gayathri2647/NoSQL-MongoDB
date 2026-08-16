# MongoDB Query Reference Guide

## 1. College Management System

### Database Setup
```javascript
use CollegeDB
```

### Insert Student Records
Insert multiple student documents with roll number, name, department, year, and marks.
```javascript
db.students.insertMany([
  {rollNo:101,name:"Arun",department:"CSE",year:2,marks:85},
  {rollNo:102,name:"Priya",department:"CSE",year:3,marks:92},
  {rollNo:103,name:"Rahul",department:"ECE",year:2,marks:78},
  {rollNo:104,name:"Divya",department:"ECE",year:3,marks:88},
  {rollNo:105,name:"Kiran",department:"IT",year:2,marks:95}
])
```

### Retrieve All Students
```javascript
db.students.find()
```

### Filter Students by Department
Find all students in CSE department.
```javascript
db.students.find({department:"CSE"})
```

### Update Student Marks
Update marks for a specific student by roll number.
```javascript
db.students.updateOne(
  {rollNo:101},
  {$set:{marks:90}}
)
```

### Delete Student Record
```javascript
db.students.deleteOne({rollNo:107})
```

### Aggregation: Average Marks by Department
Calculate average marks by department, sort in descending order, and limit to top 3 departments.
```javascript
db.students.aggregate([
  {$group:{_id:"$department",averageMarks:{$avg:"$marks"}}},
  {$project:{_id:0,department:"$_id",averageMarks:1}},
  {$sort:{averageMarks:-1}},
  {$limit:3}
])
```


---

## 2. Hospital Management System

### Database Setup
```javascript
use HospitalDB
```

### Insert Patient Records
Insert multiple patient documents with ID, name, age, gender, disease, and assigned doctor.
```javascript
db.patients.insertMany([
  {patientId:1,name:"Anu",age:25,gender:"Female",disease:"Fever",doctor:"Dr. Kumar"},
  {patientId:2,name:"Ravi",age:40,gender:"Male",disease:"Diabetes",doctor:"Dr. Priya"},
  {patientId:3,name:"Meena",age:32,gender:"Female",disease:"Fever",doctor:"Dr. Kumar"},
  {patientId:4,name:"Arun",age:55,gender:"Male",disease:"Diabetes",doctor:"Dr. Priya"},
  {patientId:5,name:"Divya",age:28,gender:"Female",disease:"Fever",doctor:"Dr. Arun"}
])
```

### Retrieve All Patients
```javascript
db.patients.find()
```

### Filter Patients by Disease
Find all patients with a specific disease (Fever).
```javascript
db.patients.find({disease:"Fever"})
```

### Update Patient Age
Update age for a specific patient by patient ID.
```javascript
db.patients.updateOne(
  {patientId:1},
  {$set:{age:26}}
)
```

### Delete Patient Record
```javascript
db.patients.deleteOne({patientId:6})
```

### Aggregation: Patient Count by Doctor for Specific Disease
Match patients with Fever, group by doctor, and count patients per doctor.
```javascript
db.patients.aggregate([
  {$match:{disease:"Fever"}},
  {$group:{_id:"$doctor",patientCount:{$sum:1}}},
  {$project:{_id:0,doctor:"$_id",patientCount:1}},
  {$sort:{patientCount:-1}}
])
```


---

## 3. Library Management System

### Database Setup
```javascript
use LibraryDB
```

### Insert Book Records
Insert multiple book documents with ISBN, title, author, category, price, and availability status.
```javascript
db.books.insertMany([
  {ISBN:"B101",title:"MongoDB Basics",author:"John",category:"Database",price:850,availability:true},
  {ISBN:"B102",title:"Python Programming",author:"James",category:"Programming",price:1200,availability:true},
  {ISBN:"B103",title:"Data Science",author:"Smith",category:"Data Science",price:1500,availability:true},
  {ISBN:"B104",title:"Machine Learning",author:"Andrew",category:"AI",price:1800,availability:false},
  {ISBN:"B105",title:"Web Development",author:"David",category:"Web",price:950,availability:true},
  {ISBN:"B106",title:"Artificial Intelligence",author:"Alan",category:"AI",price:2000,availability:true},
  {ISBN:"B107",title:"Cloud Computing",author:"Robert",category:"Cloud",price:1750,availability:true},
  {ISBN:"B108",title:"Cyber Security",author:"Kevin",category:"Security",price:1600,availability:true}
])
```

### Retrieve All Books
```javascript
db.books.find()
```

### Filter Books by Category
Find all books in AI category.
```javascript
db.books.find({category:"AI"})
```

### Update Book Price
Update price for a specific book by ISBN.
```javascript
db.books.updateOne(
  {ISBN:"B101"},
  {$set:{price:900}}
)
```

### Delete Book Record
```javascript
db.books.deleteOne({ISBN:"B105"})
```

### Aggregation: Top 5 Most Expensive Available Books
Filter available books, project specific fields, sort by price, and limit to top 5.
```javascript
db.books.aggregate([
  {$match:{availability:true}},
  {$project:{_id:0,title:1,author:1,price:1}},
  {$sort:{price:-1}},
  {$limit:5}
])
```


---

## 4. Bank Management System

### Database Setup
```javascript
use BankDB
```

### Insert Account Records
Insert multiple account documents with account number, customer name, account type, balance, and branch.
```javascript
db.accounts.insertMany([
  {accountNo:"A101",customerName:"Arun",accountType:"Savings",balance:50000,branch:"Madurai"},
  {accountNo:"A102",customerName:"Priya",accountType:"Current",balance:85000,branch:"Chennai"},
  {accountNo:"A103",customerName:"Rahul",accountType:"Savings",balance:65000,branch:"Madurai"},
  {accountNo:"A104",customerName:"Divya",accountType:"Savings",balance:95000,branch:"Coimbatore"},
  {accountNo:"A105",customerName:"Kiran",accountType:"Current",balance:120000,branch:"Chennai"},
  {accountNo:"A106",customerName:"Meena",accountType:"Savings",balance:45000,branch:"Trichy"},
  {accountNo:"A107",customerName:"Vijay",accountType:"Current",balance:110000,branch:"Coimbatore"}
])
```

### Retrieve All Accounts
```javascript
db.accounts.find()
```

### Update Account Balance
Update balance for a specific account by account number.
```javascript
db.accounts.updateOne(
  {accountNo:"A101"},
  {$set:{balance:55000}}
)
```

### Delete Account Record
```javascript
db.accounts.deleteOne({accountNo:"A106"})
```

### Aggregation: Top 5 Branches by Average Balance
Calculate average balance per branch, sort in descending order, and limit to top 5.
```javascript
db.accounts.aggregate([
  {$group:{_id:"$branch",averageBalance:{$avg:"$balance"}}},
  {$project:{_id:0,branch:"$_id",averageBalance:1}},
  {$sort:{averageBalance:-1}},
  {$limit:5}
])
```


---

## 5. Shop Management System

### Database Setup
```javascript
use ShopDB
```

### Insert Product Records
Insert multiple product documents with ID, name, category, brand, price, and stock quantity.
```javascript
db.products.insertMany([
  {productId:1,name:"Laptop",category:"Electronics",brand:"Dell",price:55000,stock:10},
  {productId:2,name:"Mobile",category:"Electronics",brand:"Samsung",price:25000,stock:20},
  {productId:3,name:"Headphones",category:"Electronics",brand:"Sony",price:5000,stock:30},
  {productId:4,name:"Keyboard",category:"Accessories",brand:"Logitech",price:2500,stock:15},
  {productId:5,name:"Mouse",category:"Accessories",brand:"HP",price:1200,stock:25},
  {productId:6,name:"Monitor",category:"Electronics",brand:"LG",price:18000,stock:12}
])
```

### Retrieve All Products
```javascript
db.products.find()
```

### Filter Products by Category
Find all products in Electronics category.
```javascript
db.products.find({category:"Electronics"})
```

### Update Product Stock
Update stock quantity for a specific product by product ID.
```javascript
db.products.updateOne(
  {productId:1},
  {$set:{stock:15}}
)
```

### Delete Product Record
```javascript
db.products.deleteOne({productId:6})
```

### Aggregation: Top 10 Most Expensive Electronics
Filter electronics products, project specific fields, sort by price, and limit to top 10.
```javascript
db.products.aggregate([
  {$match:{category:"Electronics"}},
  {$project:{_id:0,name:1,brand:1,price:1}},
  {$sort:{price:-1}},
  {$limit:10}
])
```


---

## 6. Employee Management System

### Database Setup
```javascript
use EmployeeDB
```

### Insert Employee Records
Insert multiple employee documents with ID, name, department, designation, salary, and experience.
```javascript
db.employees.insertMany([
  {employeeId:101,name:"Arun",department:"IT",designation:"Developer",salary:50000,experience:2},
  {employeeId:102,name:"Priya",department:"HR",designation:"Manager",salary:65000,experience:5},
  {employeeId:103,name:"Rahul",department:"IT",designation:"Developer",salary:55000,experience:3},
  {employeeId:104,name:"Divya",department:"Finance",designation:"Accountant",salary:60000,experience:4},
  {employeeId:105,name:"Kiran",department:"IT",designation:"Manager",salary:75000,experience:7},
  {employeeId:106,name:"Meena",department:"HR",designation:"Executive",salary:45000,experience:2}
])
```

### Retrieve All Employees
```javascript
db.employees.find()
```

### Filter Employees by Department
Find all employees in IT department.
```javascript
db.employees.find({department:"IT"})
```

### Update Employee Salary
Update salary for a specific employee by employee ID.
```javascript
db.employees.updateOne(
  {employeeId:101},
  {$set:{salary:55000}}
)
```

### Delete Employee Record
```javascript
db.employees.deleteOne({employeeId:106})
```

### Aggregation: Department Statistics
Calculate average salary and total employee count per department, sorted by average salary.
```javascript
db.employees.aggregate([
  {$group:{
    _id:"$department",
    averageSalary:{$avg:"$salary"},
    totalEmployees:{$sum:1}
  }},
  {$project:{
    _id:0,
    department:"$_id",
    averageSalary:1,
    totalEmployees:1
  }},
  {$sort:{averageSalary:-1}}
])
```


---

## 7. Movie Management System

### Database Setup
```javascript
use MovieDB
```

### Insert Movie Records
Insert multiple movie documents with name, director, genre, year, rating, and actors array.
```javascript
db.movies.insertMany([
  {name:"Movie A",director:"Director A",genre:"Action",year:2021,rating:8.5,actors:["Actor A","Actor B"]},
  {name:"Movie B",director:"Director B",genre:"Drama",year:2022,rating:9.1,actors:["Actor C","Actor D"]},
  {name:"Movie C",director:"Director C",genre:"Comedy",year:2020,rating:8.8,actors:["Actor E","Actor F"]},
  {name:"Movie D",director:"Director D",genre:"Action",year:2023,rating:9.3,actors:["Actor G","Actor H"]},
  {name:"Movie E",director:"Director E",genre:"Thriller",year:2024,rating:8.9,actors:["Actor I","Actor J"]},
  {name:"Movie F",director:"Director F",genre:"Drama",year:2025,rating:9.5,actors:["Actor K","Actor L"]},
  {name:"Movie G",director:"Director G",genre:"Action",year:2022,rating:8.7,actors:["Actor M","Actor N"]}
])
```

### Retrieve All Movies
```javascript
db.movies.find()
```

### Filter Movies by Genre
Find all movies in Action genre.
```javascript
db.movies.find({genre:"Action"})
```

### Update Movie Rating
Update rating for a specific movie by name.
```javascript
db.movies.updateOne(
  {name:"Movie A"},
  {$set:{rating:8.7}}
)
```

### Delete Movie Record
```javascript
db.movies.deleteOne({name:"Movie G"})
```

### Aggregation: Top 5 Highest Rated Movies After 2020
Filter movies released after 2020, sort by rating, and limit to top 5.
```javascript
db.movies.aggregate([
  {$match:{year:{$gt:2020}}},
  {$sort:{rating:-1}},
  {$limit:5}
])
```


// =====================================================
// 8. TRAVEL MANAGEMENT SYSTEM
// =====================================================

use TravelDB

db.tourists.insertMany([
  {touristId:1,name:"Arun",destination:"Goa",age:25,country:"India",packageCost:25000},
  {touristId:2,name:"Priya",destination:"Goa",age:28,country:"India",packageCost:30000},
  {touristId:3,name:"Rahul",destination:"Kerala",age:30,country:"India",packageCost:22000},
  {touristId:4,name:"Divya",destination:"Kerala",age:26,country:"India",packageCost:28000},
  {touristId:5,name:"John",destination:"Dubai",age:35,country:"USA",packageCost:75000},
  {touristId:6,name:"Kiran",destination:"Dubai",age:32,country:"India",packageCost:85000}
])

db.tourists.find()

db.tourists.find({destination:"Goa"})

db.tourists.updateOne(
  {touristId:1},
  {$set:{packageCost:27000}}
)

db.tourists.deleteOne({touristId:6})

db.tourists.aggregate([
  {$group:{_id:"$destination",averageCost:{$avg:"$packageCost"}}},
  {$project:{_id:0,destination:"$_id",averageCost:1}},
  {$sort:{averageCost:-1}}
])


// =====================================================
// 9. HOTEL BOOKING MANAGEMENT SYSTEM
// =====================================================

use HotelDB

db.bookings.insertMany([
  {bookingId:1,customerName:"Arun",hotel:"Hotel A",roomType:"Deluxe",nights:3,amount:15000},
  {bookingId:2,customerName:"Priya",hotel:"Hotel B",roomType:"Suite",nights:2,amount:20000},
  {bookingId:3,customerName:"Rahul",hotel:"Hotel A",roomType:"Standard",nights:2,amount:8000},
  {bookingId:4,customerName:"Divya",hotel:"Hotel C",roomType:"Deluxe",nights:4,amount:24000},
  {bookingId:5,customerName:"Kiran",hotel:"Hotel B",roomType:"Suite",nights:3,amount:30000},
  {bookingId:6,customerName:"Meena",hotel:"Hotel A",roomType:"Suite",nights:2,amount:18000}
])

db.bookings.find()

db.bookings.find({hotel:"Hotel A"})

db.bookings.updateOne(
  {bookingId:1},
  {$set:{amount:16000}}
)

db.bookings.deleteOne({bookingId:6})

db.bookings.aggregate([
  {$group:{_id:"$hotel",totalRevenue:{$sum:"$amount"}}},
  {$project:{_id:0,hotel:"$_id",totalRevenue:1}},
  {$sort:{totalRevenue:-1}},
  {$limit:5}
])


// =====================================================
// 10. ECOMMERCE MANAGEMENT SYSTEM
// =====================================================

use EcommerceDB

db.orders.insertMany([
  {orderId:1,customer:"Arun",product:"Laptop",category:"Electronics",quantity:1,price:55000,orderDate:"2026-08-01"},
  {orderId:2,customer:"Priya",product:"Mobile",category:"Electronics",quantity:2,price:25000,orderDate:"2026-08-02"},
  {orderId:3,customer:"Rahul",product:"Shoes",category:"Fashion",quantity:2,price:3000,orderDate:"2026-08-03"},
  {orderId:4,customer:"Divya",product:"Watch",category:"Fashion",quantity:1,price:5000,orderDate:"2026-08-04"},
  {orderId:5,customer:"Kiran",product:"Headphones",category:"Electronics",quantity:3,price:4000,orderDate:"2026-08-05"},
  {orderId:6,customer:"Meena",product:"Bag",category:"Fashion",quantity:2,price:2500,orderDate:"2026-08-06"}
])

db.orders.find()

db.orders.find({category:"Electronics"})

db.orders.updateOne(
  {orderId:1},
  {$set:{quantity:2}}
)

db.orders.deleteOne({orderId:6})

db.orders.aggregate([
  {$project:{
    category:1,
    orderValue:{$multiply:["$quantity","$price"]}
  }},
  {$group:{
    _id:"$category",
    averageOrderValue:{$avg:"$orderValue"}
  }},
  {$project:{
    _id:0,
    category:"$_id",
    averageOrderValue:1
  }}
])


// =====================================================
// 11. SPORTS MANAGEMENT SYSTEM
// =====================================================

use SportsDB

db.players.insertMany([
  {playerName:"Virat",team:"India",sport:"Cricket",age:35,matches:100,runsGoals:8500,country:"India"},
  {playerName:"Rohit",team:"India",sport:"Cricket",age:37,matches:90,runsGoals:7000,country:"India"},
  {playerName:"Smith",team:"Australia",sport:"Cricket",age:34,matches:85,runsGoals:6500,country:"Australia"},
  {playerName:"Warner",team:"Australia",sport:"Cricket",age:38,matches:95,runsGoals:7200,country:"Australia"},
  {playerName:"Root",team:"England",sport:"Cricket",age:33,matches:80,runsGoals:6800,country:"England"},
  {playerName:"Buttler",team:"England",sport:"Cricket",age:34,matches:75,runsGoals:5000,country:"England"}
])

db.players.find()

db.players.find({team:"India"})

db.players.updateOne(
  {playerName:"Virat"},
  {$set:{runsGoals:8700}}
)

db.players.deleteOne({playerName:"Buttler"})

db.players.aggregate([
  {$group:{
    _id:"$team",
    averagePerformance:{$avg:"$runsGoals"}
  }},
  {$project:{
    _id:0,
    team:"$_id",
    averagePerformance:1
  }},
  {$sort:{averagePerformance:-1}},
  {$limit:3}
])


// =====================================================
// 12. SCHOOL MANAGEMENT SYSTEM
// =====================================================

use SchoolDB

db.students.insertMany([
  {
    studentId:1,
    name:"Arun",
    age:15,
    grade:10,
    enrolledCourses:["Maths","Science","English"]
  },
  {
    studentId:2,
    name:"Priya",
    age:16,
    grade:10,
    enrolledCourses:["Maths","Computer Science","English"]
  },
  {
    studentId:3,
    name:"Rahul",
    age:15,
    grade:10,
    enrolledCourses:["Science","Computer Science"]
  },
  {
    studentId:4,
    name:"Divya",
    age:16,
    grade:11,
    enrolledCourses:["Maths","Science"]
  }
])

db.students.find()

db.students.find({grade:10})

db.students.updateOne(
  {studentId:1},
  {$push:{enrolledCourses:"Computer Science"}}
)

db.students.deleteOne({studentId:4})

db.students.aggregate([
  {$unwind:"$enrolledCourses"},
  {$project:{
    _id:0,
    studentId:1,
    name:1,
    course:"$enrolledCourses"
  }}
])

db.students.aggregate([
  {$unwind:"$enrolledCourses"},
  {$group:{
    _id:"$enrolledCourses",
    studentCount:{$sum:1}
  }},
  {$project:{
    _id:0,
    course:"$_id",
    studentCount:1
  }},
  {$sort:{studentCount:-1}}
])