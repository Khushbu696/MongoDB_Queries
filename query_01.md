# MongoDB Queries: Section A

**Q1.** Insert a new company with all fields.  
```js
db.companies.insertOne({
  name: "Amazon",
  location: "Hyderabad",
  headcount: 10000,
  salaryBand: { base: 15, bonus: 5, stock: 10 },
  benefits: ["Gym", "Cafeteria"],
  criteria: { cgpa: 7.5, skills: ["Java", "Node.js"] },
  rounds: [
    { round: 1, type: "Aptitude" },
    { round: 2, type: "Technical" },
    { round: 3, type: "HR" }
  ]
});
```

**Q2.** Insert multiple companies at once.  
```js
db.companies.insertMany([
  { name: "Google", location: "Bangalore", headcount: 20000 },
  { name: "Microsoft", location: "Hyderabad", headcount: 15000 }
]);
```

**Q3.** Find all companies.  
```js
db.companies.find();
```

**Q4.** Find company with name "Amazon".  
```js
db.companies.find({ name: "Amazon" });
```

**Q5.** Find companies in Hyderabad.  
```js
db.companies.find({ location: "Hyderabad" });
```

**Q6.** Find companies with base salary > 12.  
```js
db.companies.find({ "salaryBand.base": { $gt: 12 } });
```

**Q7.** Find companies offering "Gym" benefit.  
```js
db.companies.find({ benefits: "Gym" });
```

**Q8.** Find companies requiring CGPA >= 7.  
```js
db.companies.find({ "criteria.cgpa": { $gte: 7 } });
```

**Q9.** Find companies with "Technical" round.  
```js
db.companies.find({ "rounds.type": "Technical" });
```

**Q10.** Find companies with Java skill.  
```js
db.companies.find({ "criteria.skills": "Java" });
```


**Q11.** Find companies with at least 4 interview rounds.  
```js
db.companies.find({ "rounds.3": { $exists: true } });
```

**Q12.** Find companies with headcount > 5000.  
```js
db.companies.find({ headcount: { $gt: 5000 } });
```

**Q13.** Insert a company with only name and location.  
```js
db.companies.insertOne({ name: "Infosys", location: "Pune" });
```

**Q14.** Update Amazon’s bonus to 6.  
```js
db.companies.updateOne(
  { name: "Amazon" },
  { $set: { "salaryBand.bonus": 6 } }
);
```

**Q15.** Update all companies in Hyderabad to add benefit = "Free Snacks".  
```js
db.companies.updateMany(
  { location: "Hyderabad" },
  { $addToSet: { benefits: "Free Snacks" } }
);
```

**Q16.** Add skill "Python" to Google’s criteria.  
```js
db.companies.updateOne(
  { name: "Google" },
  { $addToSet: { "criteria.skills": "Python" } }
);
```

**Q17.** Remove "Gym" from Microsoft benefits.  
```js
db.companies.updateOne(
  { name: "Microsoft" },
  { $pull: { benefits: "Gym" } }
);
```

**Q18.** Replace entire salaryBand for Netflix.  
```js
db.companies.updateOne(
  { name: "Netflix" },
  { $set: { salaryBand: { base: 20, bonus: 8, stock: 12 } } }
);
```

**Q19.** Delete company "Infosys".  
```js
db.companies.deleteOne({ name: "Infosys" });
```

**Q20.** Delete all companies with base < 10.  
```js
db.companies.deleteMany({ "salaryBand.base": { $lt: 10 } });
```


**Q21.** Use $set to add a new field isTopTier: true for Google.  
```js
db.companies.updateOne(
  { name: "Google" },
  { $set: { isTopTier: true } }
);
```

**Q22.** Use $inc to increase Amazon’s stock by 2.  
```js
db.companies.updateOne(
  { name: "Amazon" },
  { $inc: { "salaryBand.stock": 2 } }
);
```

**Q23.** Use $rename to rename field headcount → employeeCount.  
```js
db.companies.updateMany(
  {},
  { $rename: { headcount: "employeeCount" } }
);
```

**Q24.** Use $unset to remove "bonus" from salaryBand.  
```js
db.companies.updateMany(
  {},
  { $unset: { "salaryBand.bonus": "" } }
);
```

**Q25.** Insert 5 dummy companies with minimal fields.  
```js
db.companies.insertMany([
  { name: "Dummy1" },
  { name: "Dummy2" },
  { name: "Dummy3" },
  { name: "Dummy4" },
  { name: "Dummy5" }
]);
```

**Q26.** Delete all dummy companies.  
```js
db.companies.deleteMany({ name: /^Dummy/ });
```

**Q27.** Find all companies, project only name and salaryBand.  
```js
db.companies.find({}, { name: 1, salaryBand: 1 });
```

**Q28.** Find all companies, exclude _id.  
```js
db.companies.find({}, { _id: 0 });
```

**Q29.** Find only name and benefits for Microsoft.  
```js
db.companies.find(
  { name: "Microsoft" },
  { name: 1, benefits: 1, _id: 0 }
);
```

**Q30.** Count all companies in Bangalore.  
```js
db.companies.countDocuments({ location: "Bangalore" });
```


**Q31.** Count all companies requiring CGPA >= 7.0.  
```js
db.companies.countDocuments({ "criteria.cgpa": { $gte: 7.0 } });
```

**Q32.** Get distinct locations.  
```js
db.companies.distinct("location");
```

**Q33.** Get distinct benefits offered.  
```js
db.companies.distinct("benefits");
```

**Q34.** Check if any company offers stock = 20.  
```js
db.companies.findOne({ "salaryBand.stock": 20 }) !== null;
```
(or return the company)
```js
db.companies.find({ "salaryBand.stock": 20 });
```

**Q35.** Insert company with nested object { perks: { transport: true } }.  
```js
db.companies.insertOne({
  name: "Ola",
  location: "Bangalore",
  perks: { transport: true }
});
```

**Q36.** Push new round { round: 5, type: "CTO Interview" } to Meta.  
```js
db.companies.updateOne(
  { name: "Meta" },
  { $push: { rounds: { round: 5, type: "CTO Interview" } } }
);
```

**Q37.** Pull "HR" round out of Amazon’s rounds.  
```js
db.companies.updateOne(
  { name: "Amazon" },
  { $pull: { rounds: { type: "HR" } } }
);
```

**Q38.** Add "Health Insurance" only if not present in Swiggy benefits.  
```js
db.companies.updateOne(
  { name: "Swiggy" },
  { $addToSet: { benefits: "Health Insurance" } }
);
```

**Q39.** Increase base salary by 2 for all companies in Bangalore.  
```js
db.companies.updateMany(
  { location: "Bangalore" },
  { $inc: { "salaryBand.base": 2 } }
);
```

**Q40.** Delete all companies in "Delhi" (if any exist).  
```js
db.companies.deleteMany({ location: "Delhi" });
```

---