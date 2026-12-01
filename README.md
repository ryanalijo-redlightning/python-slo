import csv

FILENAME = "contacts.csv"
HEADERS = ["Name", "Phone", "Email"]


def load_contacts(filename=FILENAME):
    """Load contacts from a CSV file while handling missing or corrupted files."""
    contacts = []

    try:
        with open(filename, mode="r", newline="", encoding="utf-8") as file:
            reader = csv.reader(file)
            header = next(reader, None)

            # Verify file header integrity
            if header is None:
                return contacts
            if header != HEADERS:
                print(f"Warning: Unexpected header {header} in '{filename}'. Attempting to parse rows...")

            for line_num, row in enumerate(reader, start=2):
                # Skip completely blank lines
                if not row:
                    continue

                # Detect corrupted rows (wrong column count or missing required fields)
                if len(row) != 3 or not row[0].strip() or not row[1].strip():
                    print(f"Warning: Skipping corrupted record on line {line_num}: {row}")
                    continue

                contacts.append({
                    "name": row[0].strip(),
                    "phone": row[1].strip(),
                    "email": row[2].strip(),
                })

    except FileNotFoundError:
        print(f"Info: '{filename}' not found. A new file will be created when you add a contact.")

    except PermissionError:
        print(f"Error: Permission denied when reading '{filename}'. Check file permissions.")

    except UnicodeDecodeError:
        print(f"Error: '{filename}' contains unreadable/corrupted binary data.")

    except csv.Error as err:
        print(f"Error: CSV formatting corruption detected in '{filename}': {err}")

    except IOError as err:
        print(f"Error: Unexpected I/O failure while reading '{filename}': {err}")

    return contacts


def save_contacts(contacts, filename=FILENAME):
    """Write all contacts to the CSV file. Returns True on success, False on failure."""
    try:
        with open(filename, mode="w", newline="", encoding="utf-8") as file:
            writer = csv.writer(file)
            writer.writerow(HEADERS)
            for contact in contacts:
                writer.writerow([contact["name"], contact["phone"], contact["email"]])
        return True

    except PermissionError:
        print(f"Error: Permission denied writing to '{filename}'. Close any program using the file.")

    except IOError as err:
        print(f"Error: Failed to save contacts due to an I/O error: {err}")

    return False


def add_contact(contacts):
    """Prompt the user for contact details and save to disk."""
    name = input("Enter Name: ").strip()
    phone = input("Enter Phone: ").strip()
    email = input("Enter Email (optional): ").strip()

    if not name or not phone:
        print("Error: Name and Phone are required.")
        return

    contacts.append({"name": name, "phone": phone, "email": email})

    if save_contacts(contacts):
        print(f"Contact '{name}' added successfully.")
    else:
        # Roll back in-memory change if disk write failed
        contacts.pop()
        print("Contact was not saved due to a file error.")


def search_contacts(contacts):
    """Search contacts by partial name or phone number."""
    query = input("Enter name or phone to search: ").strip().lower()
    if not query:
        print("Search query cannot be empty.")
        return

    matches = [
        c for c in contacts
        if query in c["name"].lower() or query in c["phone"].lower()
    ]

    if not matches:
        print("No matching contacts found.")
        return

    print(f"\nFound {len(matches)} match(es):")
    for idx, c in enumerate(matches, start=1):
        print(f"  {idx}. {c['name']} | Phone: {c['phone']} | Email: {c['email'] or 'N/A'}")


def delete_contact(contacts):
    """Delete a contact by exact name (case-insensitive) and update the file."""
    target = input("Enter the exact name of the contact to delete: ").strip().lower()
    if not target:
        print("Name cannot be empty.")
        return

    for idx, contact in enumerate(contacts):
        if contact["name"].lower() == target:
            removed = contacts.pop(idx)
            if save_contacts(contacts):
                print(f"Deleted contact '{removed['name']}'.")
            else:
                # Restore contact in memory if disk write failed
                contacts.insert(idx, removed)
                print("Deletion aborted because the file could not be updated.")
            return

    print(f"No contact found with the name '{target}'.")


def view_all_contacts(contacts):
    """Display all stored contacts."""
    if not contacts:
        print("Contact book is empty.")
        return

    print(f"\nAll Contacts ({len(contacts)}):")
    for idx, c in enumerate(contacts, start=1):
        print(f"  {idx}. {c['name']} | Phone: {c['phone']} | Email: {c['email'] or 'N/A'}")


def main():
    contacts = load_contacts()

    while True:
        print("\n--- Contact Book Menu ---")
        print("1. Add Contact")
        print("2. Search Contact")
        print("3. Delete Contact")
        print("4. View All Contacts")
        print("5. Exit")

        choice = input("Choose an option (1-5): ").strip()

        if choice == "1":
            add_contact(contacts)
        elif choice == "2":
            search_contacts(contacts)
        elif choice == "3":
            delete_contact(contacts)
        elif choice == "4":
            view_all_contacts(contacts)
        elif choice == "5":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Please enter a number between 1 and 5.")


if __name__ == "__main__":
    main()
