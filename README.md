# My-first-project-
# Smart Student Management System

students = []

# Student Class
class Student:

    def __init__(self, name, marks, attendance):
        self.name = name
        self.marks = marks
        self.attendance = attendance

    def show_details(self):

        print("\nName:", self.name)
        print("Marks:", self.marks)
        print("Attendance:", self.attendance, "%")

        # Grade Calculation
        if self.marks >= 90:
            print("Grade: A")

        elif self.marks >= 75:
            print("Grade: B")

        else:
            print("Grade: C")


# Add Student
def add_student():

    name = input("Enter Student Name: ")
    marks = int(input("Enter Marks: "))
    attendance = int(input("Enter Attendance: "))

    s = Student(name, marks, attendance)

    students.append(s)

    print("Student Added Successfully!\n")


# Show All Students
def show_students():

    if len(students) == 0:
        print("No Student Records Found.\n")
        return

    print("\n----- Student Records -----")

    for student in students:
        student.show_details()


# Search Student
def search_student():

    search_name = input("Enter Student Name to Search: ")

    found = False

    for student in students:

        if student.name.lower() == search_name.lower():

            student.show_details()

            found = True

    if found == False:
        print("Student Not Found.\n")


# Delete Student
def delete_student():

    delete_name = input("Enter Student Name to Delete: ")

    for student in students:

        if student.name.lower() == delete_name.lower():

            students.remove(student)

            print("Student Deleted Successfully!\n")

            return

    print("Student Not Found.\n")


# Main Menu
while True:

    print("\n===== Smart Student Management System =====")

    print("1. Add Student")
    print("2. Show Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        add_student()

    elif choice == "2":
        show_students()

    elif choice == "3":
        search_student()

    elif choice == "4":
        delete_student()

    elif choice == "5":
        print("Thank You!")
        break

    else:
        print("Invalid Choice! Try Again.")
