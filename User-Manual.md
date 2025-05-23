
# Welcome to the *Space Invaders* Wiki!

## 👨‍🚀 Our Team  
**Illia Volkov**, **Veronika Ihnashkina**  

_We were inspired by the classic game "Space Invaders", originally published by Taito in 1978._

---

## 🎮 Start Menu

When the program launches, you're greeted by the **Start Menu**:

![Start Menu](https://github.com/user-attachments/assets/4c90109c-f462-47e4-a22f-e4d903bbc1fd)

- The game title is displayed in **yellow** using `font_rom8x16`.
- The two additional lines are shown in **green** and **red**, using `font_prop14x16`, fulfilling the requirement for multiple fonts.
- The line **"Press any button to start"** will blink for 30 seconds and then disappear completely.

After pressing any button, you proceed to the next menu:

![Menu Navigation](https://github.com/user-attachments/assets/93871788-e711-4b0c-8433-8a4bd277353e)

Here, you can:
- Start a **Single Game**
- Choose **Multiplayer**
- Access **Settings**, where you can pick between **Regular Mode** and **Bizarre Mode**

---

## 🚀 Single Game

In **Single Game** and **Regular Mode**, you play as an astronaut piloting a spaceship, fighting off alien invaders.

### 👾 Game Rules:
- Your **score** is displayed in the bottom-left corner.
- There are **5 rows of aliens**:
  - Rows 1: 20 points per alien
  - Rows 2 & 3: 10 points each
  - Row 4 & 5: 30 points each
- A **special spaceship** flies above the aliens — defeating it gives **100 points**.
  - Defeated alien: **green LED**
  - Defeated spaceship: **light blue LED**

![Gameplay](https://github.com/user-attachments/assets/a1a9a271-1bac-4e06-9e93-b315d4570823)
![Enemy LED](https://github.com/user-attachments/assets/fa3a6cad-19d2-485c-80b2-bb89dfc42ba8)

After clearing all the aliens (excluding the spaceship), you advance to the **next level**. The further you progress, the **darker the sky** becomes, symbolizing deeper space.

- Your ship can only fire **one bullet at a time**, which must either hit an enemy or leave the screen before you can shoot again.
- Enemies also shoot back.
- You have **three lives**. The game ends when you lose them all, or if enemies reach the bottom.

![Game Over](https://github.com/user-attachments/assets/22b04049-9586-4da7-9df1-0d026cb4045e)

Your **high score** is saved in the `score.txt` file.

---

## 🃏 Bizarre Mode

In **Bizarre Mode**, things get a little crazy — and we hope it makes you smile!

- The main character is **Harley Quinn**, who is battling superheroes to earn her place in the **Legion of Doom**, now based on the moon thanks to **Lex Luthor**.
- The rules are the same, but your enemies are superheroes.
- In multiplayer, the second player gets to play as **Poison Ivy**.

---

## 👥 Multiplayer

**Multiplayer Mode** follows the same core rules, but with **two players**.

- Each player has their **own score and lives**.
- This adds a **competitive element**, where you can try to outscore your friend.

![Multiplayer Gameplay](https://github.com/user-attachments/assets/e1a6f124-d0f4-4d2f-93eb-79e432058d18)
![Multiplayer HUD](https://github.com/user-attachments/assets/48991856-6d37-4306-9c71-4872c602a27d)

---

> 📝 Якщо ви мали на увазі щось конкретне під фразою "Ашч пкфььфк фтв згтсегфд ьшіефлуі", можливо, це була випадкова помилка на клавіатурі. Якщо це має сенс — уточніть, будь ласка!

