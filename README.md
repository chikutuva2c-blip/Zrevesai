class User:
    def __init__(self, username, password):
        self.username = username
        self.password = password

    def login(self, username, password):
        return self.username == username and self.password == password


class Crop:
    def __init__(self, name, status):
        self.name = name
        self.status = status

    def update_status(self, new_status):
        self.status = new_status

    def display(self):
        print(f"Crop: {self.name}, Status: {self.status}")


class CouraSenseApp:
    def __init__(self):
        self.user = User("admin", "1234")
        self.crops = []

    def login(self):
        print("=== CouraSense Login ===")
        username = input("Enter username: ")
        password = input("Enter password: ")

        if self.user.login(username, password):
            print("Login successful!\n")
            return True
        else:
            print("Invalid credentials!\n")
            return False

    def add_crop(self):
        try:
            name = input("Enter crop name: ")
            status = input("Enter crop status (Good/Poor): ")
            crop = Crop(name, status)
            self.crops.append(crop)
            print("Crop added successfully!\n")
        except Exception as e:
            print("Error adding crop:", e)

    def view_crops(self):
        if not self.crops:
            print("No crops available.\n")
        else:
            for crop in self.crops:
                crop.display()
            print()

    def weather_check(self):
        try:
            rainfall = float(input("Enter rainfall level (mm): "))
            if rainfall < 20:
                print("⚠ Irrigation needed!\n")
            else:
                print("No irrigation required.\n")
        except ValueError:
            print("Invalid input! Please enter a number.\n")

    def menu(self):
        while True:
            print("=== CouraSense Menu ===")
            print("1. Add Crop")
            print("2. View Crops")
            print("3. Weather Check")
            print("4. Exit")

            choice = input("Choose an option: ")

            if choice == "1":
                self.add_crop()
            elif choice == "2":
                self.view_crops()
            elif choice == "3":
                self.weather_check()
            elif choice == "4":
                print("Exiting CouraSense...")
                break
            else:
                print("Invalid option!\n")


# Run the app
app = CouraSenseApp()
if app.login():
    app.menu()
