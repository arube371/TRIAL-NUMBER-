# TRIAL-NUMBER-[week7.py](https://github.com/user-attachments/files/22710114/week7.py)
# KIDEGANONO LAWRENCE  M25B13/025
# Function to calculate area and perimeter of a rectangle
def calculate_rectangle_properties(length, width):
    area = length * width
    perimeter = 2 * (length + width)
    return area, perimeter
def main():
    length = float(input("enter the length of the rectangle:"))
    width = float(input("enter the width of the rectangle:"))
    area, perimeter = calculate_rectangle_properties(length, width)
    print(f"Area: {area}")
    print(f"perimeter: {perimeter}")
    another = input("Do you want to calculate for another rectangle? (yes/no):")
    if another != 'yes':
        print("thank you for using the calculation!")
        return
if __name__ =="__main__":
    main()

def determine_grade(score):
    if 80 <= score >= 100:
        return "A"
    elif 70<= score >80:
        return "B"
    elif 60<= score >70:
        return "C"
    elif 50<= score >60:
        return "D"
    else:
        return "F"
def main():
    try:
        score = float(input("Enter the score (0-100): "))
        grade= determine_grade(score)
        print(f"The corresponding grade is: {grade}")
    except ValueError:
        print("Invalid input. please enter a numerical value,")

if __name__ == "__main__":
    main()

def sum_of_numbers(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total 
def main():
    n = int(input("Enter a positive integer:"))
    result = sum_of_numbers(n)
    print(f"sum of even numbers: {result}")

if __name__ =="__main__":
    main()

def is_prime(n):
    """check if a number is prime."""
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(n**0.5) + 1, 2):
        if n % i == 0:
            return False
        return True
def main():
    num = int(input("Enter a positive interger:"))
    if is_prime(num):
        print(f"{num} is a prime number.")
    else:
        print(f"{num} is a not prime number.")
if __name__ =="__main__":
    main()

def main():
    numbers =[]
    for _ in range(5):
        num = float(input("Enter a numbers: "))
        numbers.append(num)
    maximum = max(numbers)
    minimum = min(numbers)
    average = sum(numbers) / len(numbers)
    print(f"Numbers: {numbers}")
    print(f"Maximum: {maximum}")
    print(f"Minimum: {minimum}")
    print(f"Average: {average:.2f}")
    print(f"Sorted: {sorted(numbers)}")
if __name__ =="__main__":
    main()
