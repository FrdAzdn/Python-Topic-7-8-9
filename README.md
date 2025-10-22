# TOPIC 7 (CALCULATOR PROGRAM)

operator = input("Enter an operator (+ - * /): ")
num_1 = float(input("Enter 1st number: "))
num_2 = float(input("Enter 2nd number: "))

if operator == "+":
    result = num_1 + num_2
    print(round(result, 2))

elif operator == "-":
    result = num_1 - num_2
    print(round(result, 2))

elif operator == "*":
    result = num_1 * num_2
    print(round(result, 2))

elif operator == "/":
    result = num_1 / num_2
    print(round(result, 2))

else:
    print(f"{operator} is an invalid operator!.")

# Don't forget (==) for value comparison!!!
# use 'elif' as alternative to if before going to 'else' !!!

###################################################################################
###################################################################################
###################################################################################

# TOPIC 8 (PYTHON WEIGHT CONVERTER)

weight = float(input("Enter your weight: "))
unit = input("Kilogram or Pounds? (K L): ")

if unit == "K":
    weight = weight * 2.205
    unit = "Lbs"
    print(f"Your weight is: {round (weight, 1)}{unit}.")

elif unit == "L":
    weight = weight / 2.205
    unit = "KG"
    print(f"Your weight is: {round(weight, 1)}{unit}.")

else:
    print(f"{unit} is an invalid unit!.")

# Don't forget (==) for value comparison!!!
# use 'elif' as alternative to if before going to 'else' !!!
# weight '*' or '/' by 2.205 to convert weight unit
# Don't forget to add variable weight unit to print!

###################################################################################
###################################################################################
###################################################################################

# TOPIC 9 (PYTHON TEMPERATURE CONVERTER)

temp = float(input("Enter temperature: "))
unit = input("Celcius or Fahrenheit? (C F): ")

if unit == "C":
    temp = round((9 * temp) / 5 + 32, 1)
    print(f'Your temperature is: {temp} F.')

elif unit == "F":
    temp = round ((temp - 32) * 5 / 9, 1)
    print(f'Your temperature is: {temp} C.')

else:
    print(f"{unit} is an invalid unit!.")

# Don't forget (==) for value comparison!!!
# use 'elif' as alternative to 'if' before going to 'else' !!!
# temp = round((9 * temp) / 5 + 32, 1) to convert C to F
# temp = round ((temp - 32) * 5 / 9, 1) to convert F to C
