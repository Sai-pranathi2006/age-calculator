
from datetime import date
from calendar import monthrange

print("===== AGE CALCULATOR =====")

today = date.today()

try:
    dob_input = input("Enter your date of birth (YYYY-MM-DD): ")
    birth_date = date.fromisoformat(dob_input)

    if birth_date > today:
        print("Invalid date! Birth date cannot be in the future.")

    else:
        years = today.year - birth_date.year
        months = today.month - birth_date.month
        days = today.day - birth_date.day

        if days < 0:
            months -= 1

            previous_month = today.month - 1
            previous_year = today.year

            if previous_month == 0:
                previous_month = 12
                previous_year -= 1

            days += monthrange(previous_year, previous_month)[1]

        if months < 0:
            years -= 1
            months += 12

        print("\n===== YOUR AGE =====")
        print("Years:", years)
        print("Months:", months)
        print("Days:", days)

except ValueError:
    print("Invalid date format! Please use YYYY-MM-DD.")
