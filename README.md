# Pyth.dk95
Python program to calculate simple interest and total amount basedA simple Python program to calculate simple interest and total amount based on user input for principal, rate, and time.
# Simple Interest Program

principal = float(input("Enter the principal amount: "))
rate = float(input("Enter the annual interest rate (in %): "))
time = float(input("Enter the time in years: "))

# Calculate Simple Interest
simple_interest = (principal * rate * time) / 100
total_amount = principal + simple_interest

# Display results
print("\n--- Simple Interest Calculation ---")
print(f"Principal Amount       : {principal:,.2f}")
print(f"Annual Interest Rate   : {rate}%")
print(f"Time Period            : {time} years")
print(f"Simple Interest        : {simple_interest:,.2f}")
print(f"Total Amount           : {total_amount:,.2f}")

