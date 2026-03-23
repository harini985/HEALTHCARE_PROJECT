# 🏥 Healthcare MongoDB Project

This project demonstrates basic MongoDB operations using a healthcare dataset.

## Create Database
db.use("healthcareDB")

## Create Collection
db.createCollection("patients")

## Insert Operation
db.patients.insertOne({ name: "Ravi", age: 45, disease: "Diabetes" })
Output: (See screenshot)

## Read Operation
db.patients.find().pretty()
Output: (See screenshot)

## Filter
db.patients.find({ age: { $gt: 40 } })
Output: (See screenshot)

## Projection
db.patients.find({}, { name: 1, disease: 1, _id: 0 })
Output: (See screenshot)

## Update
db.patients.updateOne(
  { name: "Ravi" },
  { $set: { disease: "Type 2 Diabetes" } }
)
Output: (See screenshot)

## Delete
db.patients.deleteOne({ name: "Arun" })
Output: (See screenshot)

## View
db.createView("chennaiPatients", "patients", [
  { $match: { city: "Chennai" } }
])
Output: (See screenshot)

## Validation
db.createCollection("patients_validation", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "age", "disease"],
      properties: {
        name: { bsonType: "string" },
        age: { bsonType: "int", minimum: 0 },
        disease: { bsonType: "string" }
      }
    }
  }
})
Output: (See screenshot)

## Screenshots
All outputs are available in the screenshots folder.

## Conclusion
This project covers CRUD operations, filtering, projection, view creation, and validation using MongoDB.
