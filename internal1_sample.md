// =====================================================
// 1. COLLEGE MANAGEMENT SYSTEM
// =====================================================

use CollegeDB

db.students.insertMany([
  {rollNo:101,name:"Arun",department:"CSE",year:2,marks:85},
  {rollNo:102,name:"Priya",department:"CSE",year:3,marks:92},
  {rollNo:103,name:"Rahul",department:"ECE",year:2,marks:78},
  {rollNo:104,name:"Divya",department:"ECE",year:3,marks:88},
  {rollNo:105,name:"Kiran",department:"IT",year:2,marks:95}
])

db.students.find()

db.students.find({department:"CSE"})

db.students.updateOne(
  {rollNo:101},
  {$set:{marks:90}}
)

db.students.deleteOne({rollNo:107})

db.students.aggregate([
  {$group:{_id:"$department",averageMarks:{$avg:"$marks"}}},
  {$project:{_id:0,department:"$_id",averageMarks:1}},
  {$sort:{averageMarks:-1}},
  {$limit:3}
])


// =====================================================
// 2. HOSPITAL MANAGEMENT SYSTEM
// =====================================================

use HospitalDB

db.patients.insertMany([
  {patientId:1,name:"Anu",age:25,gender:"Female",disease:"Fever",doctor:"Dr. Kumar"},
  {patientId:2,name:"Ravi",age:40,gender:"Male",disease:"Diabetes",doctor:"Dr. Priya"},
  {patientId:3,name:"Meena",age:32,gender:"Female",disease:"Fever",doctor:"Dr. Kumar"},
  {patientId:4,name:"Arun",age:55,gender:"Male",disease:"Diabetes",doctor:"Dr. Priya"},
  {patientId:5,name:"Divya",age:28,gender:"Female",disease:"Fever",doctor:"Dr. Arun"}
])

db.patients.find()

db.patients.find({disease:"Fever"})

db.patients.updateOne(
  {patientId:1},
  {$set:{age:26}}
)

db.patients.deleteOne({patientId:6})

db.patients.aggregate([
  {$match:{disease:"Fever"}},
  {$group:{_id:"$doctor",patientCount:{$sum:1}}},
  {$project:{_id:0,doctor:"$_id",patientCount:1}},
  {$sort:{patientCount:-1}}
])


// =====================================================
// 3. LIBRARY MANAGEMENT SYSTEM
// =====================================================

use LibraryDB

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

db.books.find()

db.books.find({category:"AI"})

db.books.updateOne(
  {ISBN:"B101"},
  {$set:{price:900}}
)

db.books.deleteOne({ISBN:"B105"})

db.books.aggregate([
  {$match:{availability:true}},
  {$project:{_id:0,title:1,author:1,price:1}},
  {$sort:{price:-1}},
  {$limit:5}
])


// =====================================================
// 4. BANK MANAGEMENT SYSTEM
// =====================================================

use BankDB

db.accounts.insertMany([
  {accountNo:"A101",customerName:"Arun",accountType:"Savings",balance:50000,branch:"Madurai"},
  {accountNo:"A102",customerName:"Priya",accountType:"Current",balance:85000,branch:"Chennai"},
  {accountNo:"A103",customerName:"Rahul",accountType:"Savings",balance:65000,branch:"Madurai"},
  {accountNo:"A104",customerName:"Divya",accountType:"Savings",balance:95000,branch:"Coimbatore"},
  {accountNo:"A105",customerName:"Kiran",accountType:"Current",balance:120000,branch:"Chennai"},
  {accountNo:"A106",customerName:"Meena",accountType:"Savings",balance:45000,branch:"Trichy"},
  {accountNo:"A107",customerName:"Vijay",accountType:"Current",balance:110000,branch:"Coimbatore"}
])

db.accounts.find()

db.accounts.updateOne(
  {accountNo:"A101"},
  {$set:{balance:55000}}
)

db.accounts.deleteOne({accountNo:"A106"})

db.accounts.aggregate([
  {$group:{_id:"$branch",averageBalance:{$avg:"$balance"}}},
  {$project:{_id:0,branch:"$_id",averageBalance:1}},
  {$sort:{averageBalance:-1}},
  {$limit:5}
])


// =====================================================
// 5. SHOP MANAGEMENT SYSTEM
// =====================================================

use ShopDB

db.products.insertMany([
  {productId:1,name:"Laptop",category:"Electronics",brand:"Dell",price:55000,stock:10},
  {productId:2,name:"Mobile",category:"Electronics",brand:"Samsung",price:25000,stock:20},
  {productId:3,name:"Headphones",category:"Electronics",brand:"Sony",price:5000,stock:30},
  {productId:4,name:"Keyboard",category:"Accessories",brand:"Logitech",price:2500,stock:15},
  {productId:5,name:"Mouse",category:"Accessories",brand:"HP",price:1200,stock:25},
  {productId:6,name:"Monitor",category:"Electronics",brand:"LG",price:18000,stock:12}
])

db.products.find()

db.products.find({category:"Electronics"})

db.products.updateOne(
  {productId:1},
  {$set:{stock:15}}
)

db.products.deleteOne({productId:6})

db.products.aggregate([
  {$match:{category:"Electronics"}},
  {$project:{_id:0,name:1,brand:1,price:1}},
  {$sort:{price:-1}},
  {$limit:10}
])


// =====================================================
// 6. EMPLOYEE MANAGEMENT SYSTEM
// =====================================================

use EmployeeDB

db.employees.insertMany([
  {employeeId:101,name:"Arun",department:"IT",designation:"Developer",salary:50000,experience:2},
  {employeeId:102,name:"Priya",department:"HR",designation:"Manager",salary:65000,experience:5},
  {employeeId:103,name:"Rahul",department:"IT",designation:"Developer",salary:55000,experience:3},
  {employeeId:104,name:"Divya",department:"Finance",designation:"Accountant",salary:60000,experience:4},
  {employeeId:105,name:"Kiran",department:"IT",designation:"Manager",salary:75000,experience:7},
  {employeeId:106,name:"Meena",department:"HR",designation:"Executive",salary:45000,experience:2}
])

db.employees.find()

db.employees.find({department:"IT"})

db.employees.updateOne(
  {employeeId:101},
  {$set:{salary:55000}}
)

db.employees.deleteOne({employeeId:106})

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


// =====================================================
// 7. MOVIE MANAGEMENT SYSTEM
// =====================================================

use MovieDB

db.movies.insertMany([
  {name:"Movie A",director:"Director A",genre:"Action",year:2021,rating:8.5,actors:["Actor A","Actor B"]},
  {name:"Movie B",director:"Director B",genre:"Drama",year:2022,rating:9.1,actors:["Actor C","Actor D"]},
  {name:"Movie C",director:"Director C",genre:"Comedy",year:2020,rating:8.8,actors:["Actor E","Actor F"]},
  {name:"Movie D",director:"Director D",genre:"Action",year:2023,rating:9.3,actors:["Actor G","Actor H"]},
  {name:"Movie E",director:"Director E",genre:"Thriller",year:2024,rating:8.9,actors:["Actor I","Actor J"]},
  {name:"Movie F",director:"Director F",genre:"Drama",year:2025,rating:9.5,actors:["Actor K","Actor L"]},
  {name:"Movie G",director:"Director G",genre:"Action",year:2022,rating:8.7,actors:["Actor M","Actor N"]}
])

db.movies.find()

db.movies.find({genre:"Action"})

db.movies.updateOne(
  {name:"Movie A"},
  {$set:{rating:8.7}}
)

db.movies.deleteOne({name:"Movie G"})

db.movies.aggregate([
  {$match:{year:{$gt:2020}}},
  {$sort:{rating:-1}},
  {$limit:5}
])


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