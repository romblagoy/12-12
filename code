total = 0
while True:
    name = input("Введите название товара (или стоп): ")
    if name == "стоп":
        break
    price = float(input("Цена товара: "))
    count = int(input("Количество: "))
    summa = price * count
    total = total + summa
    print(name, count, "x", price, "=", format(summa, ".2f"))
print("_ _ _ _ _ _ _ _ _")
print("Итого:", format(total, ".2f"))
if total >= 30000:
    discount = total * 0.10
elif total >= 10000:
    discount = total * 0.05
else:
    discount = 0
print("Скидка:", format(discount, ".2f"))
payment = total - discount
print("к оплате:", format(discount, ".2f"))
