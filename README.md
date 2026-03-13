# Student-database-by-ID
Data structure practical program 
# BST for Student Records
class StudentNode:
    def __init__(self, sid, name):
        self.sid = sid
        self.name = name
        self.left = None
        self.right = None

def insert_student(root, sid, name):
    if root is None:
        return StudentNode(sid, name)
    if sid < root.sid:
        root.left = insert_student(root.left, sid, name)
    else:
        root.right = insert_student(root.right, sid, name)
    return root

def search_student(root, sid):
    if root is None:
        return None
    if root.sid == sid:
        return root
    elif sid < root.sid:
        return search_student(root.left, sid)
    else:
        return search_student(root.right, sid)

def inorder_student(root):
    if root:
        inorder_student(root.left)
        print(f"ID: {root.sid}, Name: {root.name}")
        inorder_student(root.right)

# Main program
root = None
while True:
    print("\n1.Add Student 2.Search Student 3.Display All 4.Exit")
    ch = int(input("Enter choice: "))

    if ch == 1:
        sid = int(input("Enter Student ID: "))
        name = input("Enter Student Name: ")
        root = insert_student(root, sid, name)
    elif ch == 2:
        sid = int(input("Enter Student ID to search: "))
        student = search_student(root, sid)
        if student:
            print(f"Found: ID: {student.sid}, Name: {student.name}")
        else:
            print("Student not found")
    elif ch == 3:
        print("Student Records:")
        inorder_student(root)
    elif ch == 4:
        break
    else:
        print("Invalid choice")

output:
1.Add Student 2.Search Student 3.Display All 4.Exit
Enter choice: 1
Enter Student ID: 101
Enter Student Name: Ravi

Enter choice: 1
Enter Student ID: 102
Enter Student Name: Anu

Enter choice: 3
Student Records:
ID: 101, Name: Ravi
ID: 102, Name: Anu

Enter choice: 2
Enter Student ID to search: 102
Found: ID: 102, Name: Anu
