# query of create DB

use companyDb

# query of creating collections

db.createCollection("employees")

# query of insert one document in Collections

db.employees.insertOne({
    name: "Amit Sharma",
    age: 23,
    department: "IT",
    salary: 45000,
    city: "Delhi",
    experience: 1,
});

# query of insert many document in Collections

db.employees.insertMany([
{
name: "Riya Verma",
age: 26,
department: "HR",
salary: 38000,
city: "Mumbai",
experience: 3,
},
{
name: "Rahul Singh",
age: 29,
department: "Finance",
salary: 52000,
city: "Pune",
experience: 5,
},
{
name: "Neha Gupta",
age: 24,
department: "IT",
salary: 41000,
city: "Bangalore",
experience: 2,
},
{
name: "Karan Mehta",
age: 31,
department: "Sales",
salary: 60000,
city: "Ahmedabad",
experience: 7,
},
{
   name: "Pranshu Mishra",
  age: "24",
  department: "IT",
  salary: 25000,
  city: "Bhopal",
  experience: 1,
},
]);

# query to get first document from the collections

db.employees.findOne()
{
  _id: ObjectId('698836499d7bc9f8ceeec4a9'),
  name: 'Amit Sharma',
  age: 23,
  department: 'IT',
  salary: 45000,
  city: 'Delhi',
  experience: 1
}

# query to get first document from the employees collection whose age is 23

db.employees.findOne({age:24})
{
  _id: ObjectId('698836499d7bc9f8ceeec4ac'),
  name: 'Neha Gupta',
  age: 24,
  department: 'IT',
  salary: 41000,
  city: 'Bangalore',
  experience: 2
}

# query to get all the docs from the employees collection

db.employees.find()