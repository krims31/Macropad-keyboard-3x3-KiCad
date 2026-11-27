# 3x3 Macropad (KiCad Project)

Проект печатной платы, спроектированный с нуля в KiCad. 
Устройство представляет собой макропад с матрицей 3x3 на базе Arduino Pro Micro.

## 📸 Внешний вид
<img width="1242" height="771" alt="image" src="https://github.com/user-attachments/assets/159ec93a-0948-47aa-b3ac-643620681408" />
<img width="776" height="630" alt="image" src="https://github.com/user-attachments/assets/c66f5dcf-73a9-4b65-807d-8c33e188342d" />
<img width="1087" height="840" alt="image" src="https://github.com/user-attachments/assets/a41b7c38-3c31-4caa-a014-eea96dd700b3" />
<img width="1077" height="776" alt="image" src="https://github.com/user-attachments/assets/6e1ec565-3d00-4cd1-9b44-ce9437d2b0b2" />


## ⚙️ Характеристики
- **Микроконтроллер:** Arduino Pro Micro (ATmega32U4)
- **Матрица:** 3x3 (Column-to-Row с диодами 1N4148)
- **Дополнительно:** Кнопка аппаратного сброса (Reset), Hot-swap сокеты для переключателей.
- **ПО:** KiCad 7 (или ваша версия)

## 🛠️ Что внутри репозитория
- `*.kicad_sch` — принципиальная схема
- `*.kicad_pcb` — файл разводки печатной платы
- `Gerbers.zip` — готовые файлы для производства
