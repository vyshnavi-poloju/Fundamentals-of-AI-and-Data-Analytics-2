import csv
import json
import requests

# Step 1: Create a sample CSV file
data = [
    ["id", "name", "maths", "physics", "chemistry"],
    [1, "Aarav", 88, 92, 79],
    [2, "Bhavana", 67, 74, 70],
    [3, "Charan", 45, 52, 38],
    [4, "Divya", 95, 90, 98],
    [5, "Eshwar", 58, 61, 66],
]
with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data)

# Step 2: Read the CSV file and calculate total, percentage and grade
students = []
with open("students.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        total = int(row["maths"]) + int(row["physics"]) + int(row["chemistry"])
        percentage = round(total / 3, 2)

        if percentage >= 90:
            grade = "A+"
        elif percentage >= 75:
            grade = "A"
        elif percentage >= 60:
            grade = "B"
        elif percentage >= 40:
            grade = "C"
        else:
            grade = "F"

        student = {
            "id": int(row["id"]),
            "name": row["name"],
            "total": total,
            "percentage": percentage,
            "grade": grade,
        }
        students.append(student)

# Step 3: Get JSON data from an API (or use sample JSON if there is no internet)
try:
    url = "https://jsonplaceholder.typicode.com/users?_limit=5"
    response = requests.get(url, timeout=5)
    api_data = response.json()
    source = "Live API"
except:
    api_data = [
        {"id": 1, "email": "Sincere@april.biz", "address": {"city": "Gwenborough"}},
        {"id": 2, "email": "Shanna@melissa.tv", "address": {"city": "Wisokyburgh"}},
        {"id": 3, "email": "Nathan@yesenia.net", "address": {"city": "McKenziehaven"}},
        {"id": 4, "email": "Julianne.OConner@kory.org", "address": {"city": "South Elvis"}},
        {"id": 5, "email": "Lucio_Hettinger@annie.ca", "address": {"city": "Roscoeview"}},
    ]
    source = "Sample JSON"

# Step 4: Combine student data with API data using the id
for student in students:
    for user in api_data:
        if student["id"] == user["id"]:
            student["email"] = user["email"]
            student["city"] = user["address"]["city"]

# Step 5: Print the result
print("Data source:", source)
print()
print("ID | Name    | Total | Percentage | Grade | City")
for s in students:
    print(s["id"], "|", s["name"], "|", s["total"], "|",
          s["percentage"], "|", s["grade"], "|", s["city"])

# Step 6: Save the combined data in a JSON file
with open("combined_output.json", "w") as file:
    json.dump(students, file, indent=4)
print()
print("Saved to combined_output.json")
