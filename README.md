
**#Aşağıdakı kodda Python proqramlaşdırma dilində kalkulyator maşının sadə kodu yazılıb**


print("Kalkulyator")
print("Əməliyyat seçin: +, -, *, /")

s = input("Əməliyyat: ")
a = float(input("Birinci ədəd: "))
b = float(input("İkinci ədəd: "))

if s == "+":
    print("Nəticə:", a + b)
elif s == "-":
    print("Nəticə:", a - b)
elif s == "*":
    print("Nəticə:", a * b)
elif s == "/":
    if b != 0:
        print("Nəticə:", a / b)
    else:
        print("0-a bölmə yoxdur")
else:
    print("Error!")

# Yazılan mətndə nə qədər söz olduğunu hesablayan kod

metn = input("Mətni daxil et: ")

sozler = metn.split()
print("Söz sayı:", len(sozler))



# Aşağııdakı kodda Kompüterin seçdiyi rəqəmi tap oyununun kodu yazılıb


import random

print("🎮 'Guess the Number' oyununa xoş gəldin!")
print("1 ilə 100 arasında seçilmiş gizli ədədi tapmağa çalış!")

secret = random.randint(1, 100)
cehd = 0

while True:
    try:
        random = int(input("Təxmin et: "))
    except ValueError:
        print("Zəhmət olmasa yalnız ədəd daxil et!")
        continue

    cehd += 1

    if random < secret:
        print("Daha böyük ədəd daxil et!")
    elif random > secret:
        print("Daha kiçik ədəd daxil et!")
    else:
        print(f"Təbriklər! {cehd} cəhdə tapdın! Gizli ədəd: {secret}")
        break


# Aşağııdakı kodda daxil edilən ədədə qədər olan Fibonaççi ədələrini çap edən kod yazılıb


n = int(input("Neçə ədəd Fibonacci çap olunsun? "))

a, b = 0, 1

for _ in range(n):
    print(a, end=" ")
    a, b = b, a + b







    
