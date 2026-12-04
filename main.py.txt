
print("DAILY HABIT TRACKER")
print("\nSet goals")
study_target = float(input("\nStudy(hr) :"))
water_target = float(input("Water intake(ltr):"))
sleep_target = float(input("Sleep(7hrs minimum) :"))
workout_target = float(input("Workout(min) :"))


study_total = 0
water_total = 0
sleep_total = 0
workout_total = 0


study_missed = ""
water_missed = ""
sleep_missed = ""
workout_missed = ""


for day in range(1, 8):
    print("\nDay", day)


    study = float(input("Enter study hours: "))
    water = float(input("Enter water intake in litres: "))
    sleep = float(input("Enter sleep hours: "))
    workout = float(input("Enter workout minutes: "))


    study_total = study_total + study
    water_total = water_total + water
    sleep_total = sleep_total + sleep
    workout_total = workout_total + workout


    print("Day", day, "result:")

    if study >= study_target:
        print("Study target achieved")
    else:
        print("Study target NOT achieved")
        study_missed = study_missed + str(day) + " "

    if water >= water_target:
        print("Water target achieved")
    else:
        print("Water target NOT achieved")
        water_missed = water_missed + str(day) + " "

    if sleep >= sleep_target:
        print("Sleep target achieved")
    else:
        print("Sleep target NOT achieved")
        sleep_missed = sleep_missed + str(day) + " "

    if workout >= workout_target:
        print("Workout target achieved")
    else:
        print("Workout target NOT achieved")
        workout_missed = workout_missed + str(day) + " "

    print()


study_avg = study_total / 7
water_avg = water_total / 7
sleep_avg = sleep_total / 7
workout_avg = workout_total / 7


print("WEEKLY REPORT ")
print("Study average:", round(study_avg, 2), "hours")
print("Water average:", round(water_avg, 2), "litres")
print("Sleep average:", round(sleep_avg, 2), "hours")
print("Workout average:", round(workout_avg, 2), "minutes")
print()

print("Study missed days:", study_missed)
print("Water missed days:", water_missed)
print("Sleep missed days:", sleep_missed)
print("Workout missed days:", workout_missed)
print()


if study_avg >= study_target:
    print("Study: weekly target achieved")
else:
    print("Study: weekly target NOT achieved")

if water_avg >= water_target:
    print("Water: weekly target achieved")
else:
    print("Water: weekly target NOT achieved")

if sleep_avg >= sleep_target:
    print("Sleep: weekly target achieved")
else:
    print("Sleep: weekly target NOT achieved")

if workout_avg >= workout_target:
    print("Workout: weekly target achieved")
else:
    print("Workout: weekly target NOT achieved")